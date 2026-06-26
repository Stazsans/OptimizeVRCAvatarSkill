# Unity batch optimization pattern

Use this reference to measure an avatar's performance rank and to attach non-destructive optimization components from batch mode. It mirrors the read skill's two-pass inspection pattern: import/compile first, then `-executeMethod`.

This skill is self-contained — it does not require the read skill. If `read-vrc-unity-project` is installed you may use it to locate the avatar scene and descriptor; otherwise the `Measure` method below discovers the `VRCAvatarDescriptor` itself.

## Safety contract (applies to every script here)

- Never call `EditorSceneManager.SaveScene`, `AssetDatabase.SaveAssets`, or any prefab-save API unless the user explicitly asked to persist scene changes. Attaching components in memory and baking a throwaway clone is enough to measure final stats.
- Never trigger a VRChat SDK upload/build-and-publish action.
- Never modify original meshes, textures, materials, or controllers. Destructive texture/mesh edits are out of scope for these scripts and must be done separately, on copies, after confirmation.
- Write reports under `Temp/CodexReports/`. Create the directory before launching Unity.

## Two-pass batch workflow (PowerShell)

```powershell
$project = 'C:\path\to\AvatarProject'
$unity   = 'C:\Program Files\Unity\Hub\Editor\<exact-version>\Editor\Unity.exe'  # must match ProjectVersion.txt
$reports = Join-Path $project 'Temp\CodexReports'
New-Item -ItemType Directory -Force -Path $reports | Out-Null

# Pass 1: import the new editor script and compile. No -executeMethod yet:
# a method added this launch is not reliably callable in the same launch.
& $unity -batchmode -quit `
  -projectPath $project `
  -logFile "$reports\import.log"
if ($LASTEXITCODE -ne 0) { throw 'Unity import or compilation failed (see import.log).' }

# Pass 2: measure (PC + Android) into JSON.
& $unity -batchmode -quit `
  -projectPath $project `
  -executeMethod CodexVrcOptimizer.Measure `
  -codexScene 'Assets/Avatar/Avatar.unity' `
  -codexReport 'Temp/CodexReports/measure-before.json' `
  -logFile "$reports\measure.log"
if ($LASTEXITCODE -ne 0) { throw 'Unity measure failed (see measure.log).' }
```

Run `Measure` again after `Apply` (into `measure-after.json`) to confirm the rank dropped. Keep the editor script in `Assets/Editor/` until both passes exit; remove it (with its `.meta`) only after all Unity processes close.

## Failure interpretation (same rules as the read skill)

- Treat compiler errors as blocking; fix or remove only the new script, not unrelated project scripts.
- Treat a project-lock message as blocking — close the interactive editor or measure a deliberate copy.
- Treat a missing completion marker or missing JSON report as failure even if Unity exits zero.
- Do not classify isolated licensing / package-update / curl-shutdown / thread-abort log lines as failure when compilation succeeded, the report exists, the marker is present, and Unity exited successfully.

## Measure script — `CodexVrcOptimizer.Measure`

Computes `AvatarPerformanceStats` for PC and Android via the VRChat SDK and writes per-metric values plus the overall rank. Uses reflection over the stats object so it tolerates SDK-version field differences.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using UnityEditor;
using UnityEditor.SceneManagement;
using UnityEngine;
using VRC.SDK3.Avatars.Components;
using VRC.SDKBase.Validation.Performance;
using VRC.SDKBase.Validation.Performance.Stats;

public static class CodexVrcOptimizer
{
    public static void Measure()
    {
        var scenePath  = Argument("-codexScene");
        var reportPath = Argument("-codexReport") ?? "Temp/CodexReports/measure.json";
        if (String.IsNullOrWhiteSpace(scenePath))
            throw new ArgumentException("Missing -codexScene.");

        EditorSceneManager.OpenScene(scenePath, OpenSceneMode.Single);

        var descriptor = UnityEngine.Object
            .FindObjectsOfType<VRCAvatarDescriptor>(true)
            .FirstOrDefault();
        if (descriptor == null)
            throw new InvalidOperationException("No VRCAvatarDescriptor found in scene.");

        var lines = new List<string>
        {
            "{",
            "  \"scene\": " + Quote(scenePath) + ",",
            "  \"avatar\": " + Quote(descriptor.gameObject.name) + ",",
            "  \"platforms\": {",
            "    \"PC\": " + MeasurePlatform(descriptor.gameObject, false) + ",",
            "    \"Android\": " + MeasurePlatform(descriptor.gameObject, true),
            "  }",
            "}"
        };

        WriteReport(reportPath, String.Join("\n", lines));
        Debug.Log("CODEX_VRC_MEASURE_COMPLETE | " + reportPath);
    }

    // Returns a JSON object string of metric -> value plus the overall rating.
    private static string MeasurePlatform(GameObject avatar, bool mobile)
    {
        // CalculatePerformanceStats(string avatarName, GameObject obj, bool mobilePlatform)
        // The third parameter exists on current SDKs; fall back to the 2-arg overload.
        var stats = CalculateStats(avatar, mobile);

        var entries = new List<string>();
        foreach (var field in stats.GetType()
                     .GetFields(BindingFlags.Public | BindingFlags.Instance))
        {
            var value = field.GetValue(stats);
            if (value == null) continue;
            // Keep numeric and simple fields; skip nested SDK objects.
            if (value is int || value is float || value is long || value is bool)
                entries.Add("      " + Quote(field.Name) + ": " + JsonScalar(value));
        }

        var rating = RatingFor(stats, mobile);
        entries.Add("      \"overallRating\": " + Quote(rating));
        return "{\n" + String.Join(",\n", entries) + "\n    }";
    }

    private static object CalculateStats(GameObject avatar, bool mobile)
    {
        var t = typeof(AvatarPerformance);
        var m3 = t.GetMethod("CalculatePerformanceStats",
            new[] { typeof(string), typeof(GameObject), typeof(bool) });
        if (m3 != null)
            return m3.Invoke(null, new object[] { avatar.name, avatar, mobile });

        var m2 = t.GetMethod("CalculatePerformanceStats",
            new[] { typeof(string), typeof(GameObject) });
        if (m2 != null)
            return m2.Invoke(null, new object[] { avatar.name, avatar });

        throw new MissingMethodException(
            "AvatarPerformance.CalculatePerformanceStats not found; check SDK version.");
    }

    // Ask the SDK for the overall rating; tolerate API differences via reflection.
    private static string RatingFor(object stats, bool mobile)
    {
        try
        {
            var calc = typeof(AvatarPerformanceStats).GetMethod("GetPerformanceRatingForCategory");
            // Simplest robust path: read a precomputed overall rating field if present.
            var overall = stats.GetType().GetField("_performanceRatingCache");
            // Fall back to scanning category ratings for the worst one.
        }
        catch { /* ignore and fall through */ }

        // Worst-of: the avatar rank equals its worst category. If the SDK exposes a
        // per-category rating enumeration, scan it; otherwise report "Unknown" and rely
        // on comparing raw values against references/performance-ranking.md.
        return ScanWorstRating(stats) ?? "Unknown";
    }

    private static string ScanWorstRating(object stats)
    {
        // PerformanceRating enum order: Excellent < Good < Medium < Poor < VeryPoor.
        var ratingType = AppDomain.CurrentDomain.GetAssemblies()
            .SelectMany(SafeTypes)
            .FirstOrDefault(x => x.Name == "PerformanceRating" && x.IsEnum);
        if (ratingType == null) return null;

        var method = typeof(AvatarPerformanceStats)
            .GetMethod("GetPerformanceRatingForCategory");
        if (method == null) return null;

        var categoryType = AppDomain.CurrentDomain.GetAssemblies()
            .SelectMany(SafeTypes)
            .FirstOrDefault(x => x.Name == "AvatarPerformanceCategory" && x.IsEnum);
        if (categoryType == null) return null;

        int worst = int.MinValue;
        string worstName = null;
        foreach (var cat in Enum.GetValues(categoryType))
        {
            object rating;
            try { rating = method.Invoke(stats, new[] { cat }); }
            catch { continue; }
            if (rating == null) continue;
            int v = Convert.ToInt32(rating);
            if (v > worst) { worst = v; worstName = rating.ToString(); }
        }
        return worstName;
    }

    private static IEnumerable<Type> SafeTypes(Assembly a)
    {
        try { return a.GetTypes(); } catch { return Array.Empty<Type>(); }
    }

    // ---- helpers ----
    private static string Argument(string name)
    {
        var args = Environment.GetCommandLineArgs();
        for (var i = 0; i + 1 < args.Length; i++)
            if (String.Equals(args[i], name, StringComparison.OrdinalIgnoreCase))
                return args[i + 1];
        return null;
    }

    private static string Quote(string s) =>
        "\"" + (s ?? "").Replace("\\", "\\\\").Replace("\"", "\\\"") + "\"";

    private static string JsonScalar(object v) =>
        v is bool b ? (b ? "true" : "false")
        : Convert.ToString(v, System.Globalization.CultureInfo.InvariantCulture);

    private static void WriteReport(string reportPath, string contents)
    {
        var abs = Path.IsPathRooted(reportPath)
            ? reportPath
            : Path.Combine(Directory.GetCurrentDirectory(), reportPath);
        Directory.CreateDirectory(Path.GetDirectoryName(abs));
        File.WriteAllText(abs, contents);
    }
}
```

Notes:
- The reflection in `RatingFor`/`ScanWorstRating` exists so the script survives SDK field renames. If the SDK exposes a clean public rating API in the installed version, prefer it and simplify. When the rating cannot be resolved, fall back to comparing the emitted numeric fields against `references/performance-ranking.md`.
- Add `-codexReport 'Temp/CodexReports/measure-after.json'` on the second measurement so before/after are kept separately.

## Apply script — `CodexVrcOptimizer.Apply`

Attaches non-destructive optimization components in memory, then optionally bakes a clone so `Measure` can read the *built* stats. Uses `AddComponent` by type name + `SerializedObject`/reflection so it does not hard-link against a specific tool version. Add this as a second method in the same class.

```csharp
// using directives as above, plus:
// using System.Collections.Generic;

public static partial class CodexVrcOptimizerApply
{
    // Call with -executeMethod CodexVrcOptimizer.Apply after Measure has identified
    // which components to add. Pass the intent via args, e.g. -codexAddTraceOptimize true.
    public static void Apply()
    {
        var scenePath = Arg("-codexScene")
            ?? throw new ArgumentException("Missing -codexScene.");
        EditorSceneManager.OpenScene(scenePath, OpenSceneMode.Single);

        var descriptor = UnityEngine.Object
            .FindObjectsOfType<VRCAvatarDescriptor>(true)
            .FirstOrDefault()
            ?? throw new InvalidOperationException("No VRCAvatarDescriptor found.");
        var root = descriptor.gameObject;

        // Add AAO Trace And Optimize when requested — the safe one-click pass.
        if (Flag("-codexAddTraceOptimize"))
            AddComponentByName(root,
                "Anatawa12.AvatarOptimizer.TraceAndOptimize",
                "AAO Trace And Optimize");

        // Add d4rkAvatarOptimizer (Apply-on-Upload mode) when requested.
        if (Flag("-codexAddD4rk"))
            AddComponentByName(root,
                "d4rkAvatarOptimizer",
                "d4rkAvatarOptimizer");

        // Intentionally NOT saving the scene. To verify final stats, bake a clone:
        if (Flag("-codexBake"))
            TryManualBake(root);

        Debug.Log("CODEX_VRC_APPLY_COMPLETE");
    }

    // Resolve a component type by full or simple name across loaded assemblies.
    private static Component AddComponentByName(GameObject go, string typeName, string label)
    {
        var type = AppDomain.CurrentDomain.GetAssemblies()
            .SelectMany(a => { try { return a.GetTypes(); } catch { return Array.Empty<Type>(); } })
            .FirstOrDefault(t => t.FullName == typeName || t.Name == typeName.Split('.').Last());
        if (type == null)
        {
            Debug.LogWarning("CODEX_VRC_TOOL_MISSING | " + label + " | " + typeName);
            return null; // report missing tool; do not fail the whole run.
        }
        var existing = go.GetComponent(type);
        if (existing != null) return existing;
        return go.AddComponent(type);
    }

    // Invoke NDMF manual bake by reflection so we don't hard-depend on its API.
    private static void TryManualBake(GameObject root)
    {
        var avatarBuilder = AppDomain.CurrentDomain.GetAssemblies()
            .SelectMany(a => { try { return a.GetTypes(); } catch { return Array.Empty<Type>(); } })
            .FirstOrDefault(t => t.Name == "AvatarProcessor" && t.Namespace != null
                                 && t.Namespace.StartsWith("nadena.dev.ndmf"));
        var bake = avatarBuilder?.GetMethod("ProcessAvatarUI")
                   ?? avatarBuilder?.GetMethods()
                        .FirstOrDefault(m => m.Name.Contains("Process"));
        if (bake == null)
        {
            Debug.LogWarning("CODEX_VRC_BAKE_UNAVAILABLE | run Tools > NDMF > Manual bake avatar manually");
            return;
        }
        try { bake.Invoke(null, new object[] { root }); }
        catch (Exception e) { Debug.LogWarning("CODEX_VRC_BAKE_FAILED | " + e.Message); }
    }

    // To set a serialized field on an added component version-independently:
    //   var so = new SerializedObject(component);
    //   var p = so.FindProperty("fieldName");
    //   if (p != null) { p.boolValue = true; so.ApplyModifiedPropertiesWithoutUndo(); }
    // Always null-check FindProperty so a renamed field does not throw.

    private static string Arg(string name)
    {
        var args = Environment.GetCommandLineArgs();
        for (var i = 0; i + 1 < args.Length; i++)
            if (String.Equals(args[i], name, StringComparison.OrdinalIgnoreCase))
                return args[i + 1];
        return null;
    }
    private static bool Flag(string name) =>
        String.Equals(Arg(name), "true", StringComparison.OrdinalIgnoreCase);
}
```

Notes:
- The component type names (`Anatawa12.AvatarOptimizer.TraceAndOptimize`, `d4rkAvatarOptimizer`) must be confirmed against the installed package version; `AddComponentByName` logs `CODEX_VRC_TOOL_MISSING` and continues if a type is absent, so the run reports a missing VPM tool instead of crashing.
- Prefer adding `AAO Trace And Optimize` first, bake, re-measure. Add targeted components (Merge Skinned Mesh, atlas, simplifier) only for metrics still over the target.
- For TexTransTool atlasing and mesh simplifiers, the exact components/setup differ per tool; add them through the same `AddComponentByName` + `SerializedObject` approach, consulting each tool's docs from `optimization-tools.md`.
- Manual bake via reflection is best-effort; if it is unavailable, fall back to running `Tools > NDMF > Manual bake avatar` interactively (or the SDK build-test), then point `Measure` at the baked clone's scene/object.
