# Repository and standards

## Verified baseline

- Repository: https://github.com/ElektroStudios/MP3-DiffInspect; main at `1cfad0db5112fff7a75fe0a993b12db2031aa65a` (18 commits inspected). Attached source and remote Git blob hashes agree for all 36 compared source/project/configuration/documentation/CI files after CRLF-to-LF normalization. Treat this as a dated baseline, not a requirement to pin future work to it.
- Current assembly/file version 1.0.1.0; changelog v1.0.1 records NAudio 2.4.0, not a new UI design. `Source/MP3 DiffInspect.sln` has two projects.
- `Source/MP3 DiffInspect/MP3 DiffInspect.vbproj`: classic VB WinExe, net481, AnyCPU, Release Prefer32Bit=false, blank root namespace, `My.MyApplication` startup. Explicit Compile/EmbeddedResource/None entries must be maintained; no new SDK conversion without scope.
- `Source/MP3 DiffInspect.Tests/MP3 DiffInspect.Tests.vbproj`: SDK-style net481, assembly `MP3 DiffInspect.Tests`, root namespace `MP3DiffInspect.Tests`, AnyCPU, ProjectReference to actual app. Both projects use Strict/Explicit On, Infer Off, Compare Binary. Do not assume InternalsVisibleTo exists: current inspected AssemblyInfo does not declare it, despite the conversation.
- All 28 inspected VB files use UTF-8 BOM + CRLF; preserve actual file encoding and line endings. New code follows complete coding standards, including correct English XML documentation and no decorative dashed XML separators.

## Dependency configuration

- App PackageReference: Microsoft.NETFramework.ReferenceAssemblies.net481 1.0.3 (private assets), Microsoft.Win32.Registry 5.0.0, NAudio 2.4.0, Ookii.Dialogs.WinForms 4.0.0, System.Security.AccessControl 6.0.1, TagLibSharp 2.3.0.
- Both projects reference local `References/DevCase.net48.ThirdParty.TagLibSharp.dll` (app-relative), with accompanying XML documentation. It is an adapter used by Mp3Info for ID3 tags; do not confuse it with the NuGet TagLibSharp package or replace it without checking semantics. Test package versions of NAudio, TagLibSharp and Registry match app; Test SDK 18.11.0, MSTest.TestAdapter and MSTest.TestFramework 4.5.2, reference assemblies net481 1.0.3.
- No packages.config or direct System.Resources.Extensions PackageReference in the attached current code. The tests still contain a stale comment mentioning packages.config; it is not evidence that the old restore mechanism is active. Sonar passes GenerateResourceUsePreserializedResources=false; the app project does not explicitly set that property. Preserve actual resource representation, do not claim a specific removal commit without evidence.
- App.config targets net481, auto-generated binding redirects are enabled in the project; review effective output configuration, including existing Metadata/Immutable redirects and identity-only entries. Never restore obsolete dependencies just to resolve an unverified designer problem.
- PostBuildEvent deletes NAudio.Asio.*, NAudio.Midi.*, NAudio.Wasapi.*, NAudio.WinForms.* from app output. Do not remove NAudio dependencies actually needed by MP3 reads; check clean Release outputs and test runner copy-local behavior before changing packaging.

## Architecture

- `Mp3Info.vb`: lazy file info, stream properties, ID3 fallback, cover and frame caches, IDisposable.
- `Mp3Comparer.vb`: static pure comparison orchestration/primitives (file reads through Mp3Info). `Mp3ComparisonResult.vb`: immutable flags, summary and highlight names.
- `Form1.vb` + Designer/resx: UI coordination and independent loads. `PropertyGridHighlightOverlay.vb`: transparent child overlay on reflected internal grid view.
- `DevCase/`: local subset of control/form/property-grid extensions, theme enum, floating picture and DWM attribute enum. It is not the complete DevCase library; do not apply unrelated DevCase suite changes to these vendored helpers. NativeMethods.vb contains DwmSetWindowAttribute.
- No CLI, audio player, file synchronization, duplicate removal, music classifier, persisted theme toggle or write-back tagging workflow in this baseline. Do not import them from sibling repositories.
