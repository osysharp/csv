# Osysharp.Csv — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ReadCsv(…)` → `CsvTable.Read(…)`
  - `WriteCsv(…)` → `CsvTable.Write(…)`
- No longer public, so a project cannot call them: `CsvField(…)`, `CsvLine(…)`, `DetectSeparator(…)`, `Guard(…)`, `Unguard(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Csv@1;`, then the calls above.
