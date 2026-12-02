# Testing and verification

## Actual suite

- Six test classes, 87 TestMethod attributes and 49 DataRow attributes in inspected source; count discovered cases in real runner, not by counting attributes. Historical 126 cases / 67 portable cases passed are statements from the conversation, not newly executed results.
- Unit: Mp3ComparerPrimitivesTests, Mp3ComparisonResultTests, Mp3InfoFileNameTests. Integration: Mp3ComparerTests, Mp3InfoAudioPropertiesTests, Mp3InfoTagPropertiesTests. Unit includes GDI+ image comparisons and NAudio frame parsing, so Unit is not a guarantee of platform independence. No dedicated UI/STA suite currently; add STA tests for real WinForms changes, isolate native resources and avoid writing real settings.
- MSTest 4.5.2 with Test SDK 18.11.0: use TestMethod with DataRow, Assert.ThrowsExactly(Of T) for exact expected type; use Assert.Throws(Of T) only when derived types are intentionally allowed. Assert.HasCount, Assert.IsEmpty, comparison assertions with correct expected/actual operand order. Do not reintroduce DataTestMethod or removed ThrowsException. Test exceptions and ParamName when meaningful. Cover_IsCached must read property twice, assert non-Nothing, then compare actual references, not `AreSame(info.Cover, info.Cover)`.
- Infrastructure: Mp3FileTestBase, TempDirectory, Mp3TestFileBuilder, TestImageFactory. Use a unique temp directory per test and clean only owned fixtures after disposal. No checked-in commercial music, live music directories, random external media downloads or original user files.
- Builder generates synthetic MPEG-1 Layer III frames with headers, zero side information, configurable payload bytes, count, bitrate, sample rate and mono/stereo; no padding, frame length floor(144 * bitrateKbps * 1000 / sampleRate), 1152 samples/frame. Defaults: 40 frames, 128 kbps, 44100 Hz, stereo, zero payload. ID3v2.3 text/APIC PNG and ID3v1 are constructed independently. Expected duration from frameCount*1152/sampleRate (2 ms tolerance). These are parser fixtures, not proof of successful playback or exhaustive MPEG support. Extend with explicit VBR/padding/MPEG variants and malformed fixtures if relevant.

## Required regression coverage

- Preserve all filename cases, especially underscore and non-index leading digits; verify cache and lazy construction. Compare primitives with unequal lengths, count/order/payload mismatches, null arguments, two empty sequences, differing pixels, one/both missing images, BMP equality across independently created images.
- Integration: raw frames versus written fixture bytes, exact stream comparison short-circuit, distinct tags with same frames, each audio property difference, per-field ID3 fallback and missing fields, first APIC, independently owned decoded bitmap usable after stream closure, cached image identity and disposal, no file lock after inspection. Verify no file modification using original byte comparison/hashes for synthetic fixtures.
- Result order and labels: preserve existing two intentional exceptions (Cover and Bits Per Sample), read-only result list, metadata aggregation and audio-only difference. Test any new display labels against actual TypeDescriptor/PropertyGrid visibility.
- For relevant fixes, add regression tests for invalid/changed files, post-disposal reads and cache lifetime, transactional UI replacement, overlay reflection/scrolling, repeated loads and modal cover cleanup. Large-file and artwork memory tests should use bounded synthetic fixtures; measure managed/native resources rather than extrapolating from small tests. Do not loosen correct assertions merely to accommodate a bug.

## Windows verification (only when execution is authorized)

Use a Visual Studio Developer PowerShell with net481 targeting pack and Windows desktop runtime. Build/test actual projects, not a silently altered Linux surrogate. Example (repository root):

```powershell
$solution = 'Source\MP3 DiffInspect.sln'
$tests = 'Source\MP3 DiffInspect.Tests\MP3 DiffInspect.Tests.vbproj'
nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
msbuild $solution /p:Configuration=Release /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([System.IO.Path]::GetTempPath()) ('Mp3DiffInspect-tests-' + [Guid]::NewGuid().ToString('N'))
[System.IO.Directory]::CreateDirectory($results) | Out-Null
dotnet test $tests -c Release --no-build --filter 'TestCategory=Unit' --results-directory $results --logger 'trx;LogFileName=unit.trx'
if ($LASTEXITCODE -ne 0) { throw 'Unit tests failed.' }
dotnet test $tests -c Release --no-build --results-directory $results --logger 'trx;LogFileName=full.trx'
if ($LASTEXITCODE -ne 0) { throw 'Full test run failed.' }
foreach ($name in @('unit.trx', 'full.trx')) {
    [xml]$trx = Get-Content -LiteralPath (Join-Path $results $name) -Raw
    $c = $trx.TestRun.ResultSummary.Counters
    if ($null -eq $c -or [int]$c.executed -eq 0 -or [int]$c.failed -ne 0) { throw "Invalid or failing TRX: $name" }
    $c | Format-List
}
```

Report totals, passed, failed, skipped/not executed/inconclusive, configuration and filter. If a fixture needs Windows ACM/GDI+, report the limitation and do not claim the entire net481 suite was run under .NET 8/Linux. No build, restore or test execution when requested static-only. Manual Windows checks: load top/bottom, compare identical/different frames and tags, replace either with invalid file, inspect covers and grid highlight after scrolling/resizing, close viewer and main, test at standard and 110% text scaling, verify DWM/design surface when relevant. Static verification and a build do not establish native or visual correctness.
