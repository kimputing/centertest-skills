# Changelog

Releases are git tags `recording-to-test-v<major>.<minor>.<patch>`. The top entry must name the
current `plan schemaVersion` and `project schemaVersion` from `scripts/schema.py`
(`tests/test_changelog.py` checks it).

## 2.3.0 — widgets first, honest runs

- plan schemaVersion 2
- project schemaVersion 2

Skill text only, from feedback on tests written from descriptions and recordings; the engine is unchanged.

- New `phases/recording.md#widgets`: widgets before raw Playwright (generated getter, row cell,
  `getByLabel`, `get(id)`; raw Playwright only with a dated TODO), values read through widgets, table
  rules (`forAllPages`, `findRowCount`, never `Row.click()` / `getRowText()`), toolbar buttons and
  menus by label, `clickAndAccept()` / `clickAndReject()`, `WidgetMenuItem.close()`, dates, radios,
  password, file, tree, batch jobs. `getByLabel` may replace a `.withCssId` pin when the label is unique.
- Check the release notes before a workaround; on CenterTest 6.24 or later a radio in a row is set on
  its cell. Code that needs a newer CenterTest bumps `gradle.properties` (a new allowed edit).
- Verify: check the centers answer before a long run; checks run bare (no narrative, video,
  ReportPortal or trace); judge by `Finished scenario … with status` and the java exit code; a run
  that fails before the changed line verifies nothing; Restart vs Rerun; parallel runs from a jar
  snapshot; shared admin data cleaned up in `finally` and orphans looked for after a killed run.
- Standards checklist item 7 (widgets first); `build.gradle` repository changes, check suites and
  probe classes are never committed.

## 2.2.0 — steps edited in the recorder's Review

- plan schemaVersion 2
- project schemaVersion 2

Additive: CenterTest Recorder 1.6 lets a reviewer edit a saved recording (#58).

- Steps marked removed are left out of the plan with their actions, checks and notes.
- A step's own words are kept: new step field `description`.
- A value changed in review wins over the form the step posted, its snapshot, the dates picked in the
  step, the transaction dates and the stronger checks built from them; the item keeps the recorded
  original in `edited`. A dropdown typed in review has a warning to select it by its visible text.
- A date posted more than once in a step is read from the last non-empty post (the form as the step
  ended), as the recorder does.

## 2.1.0 — list, row and Other checks

- plan schemaVersion 2
- project schemaVersion 2

Additive: CenterTest Recorder 1.5.0 check types (#54).

- List checks (`kind: "list"`): `listRowCount`, `listIsEmpty`, `listHasRow`, `listHasNoRow` become
  `TableAssert.rowCountEquals` / `RowSelectorAssert.rowIsNotNull` / `RowSelector.assertDoesNotExist`
  on the list's generated table (`new Table(<id>, getContext())` when cssids has no key for it), with
  the `softAssertThat` form for a soft check. `listColumns` has no CenterTest assertion: written by hand.
- Row checks (`kind: "row"`): `rowContains` becomes `assertRowContains` on the row found by its cells
  (`getFirstRow().with(…)`), or by its number (`getRow(n)`).
- *Row values are* cell checks keep their row: new item field `inRow` (list, rowKey, row, page), and a
  warning when the getter does not select that row.
- `other` checks on any field, list, row or page message: `java: null`, `byHand: true`, the analyst's
  words in `other` and in the review reason. They are never dropped.
- New item fields: `listCheck`, `inRow`, `byHand`, `other` (rule `listCheck`).

## 2.0.0 — scenario wizard

- plan schemaVersion 2
- project schemaVersion 2

### Engine

- `scripts/ct.py` is the single entry point for the engine commands.
- Plans and `project.json` carry `schemaVersion`; the skill stops on a higher one than it knows.
- New plan fields: `facadeSequence`, `existingTests`, `dcColumns`, `dataRowCandidates`,
  `restartCandidates`, `seedPointCandidates`, `narration`, `parts`, `chain`.
- New project facts from `scan_project.py`: `dataWorkbooks`, `sharedValuesUsage`,
  `negativeProtocol`, `suites`, `componentEffects`, `testFlows`.
- Workbook reader (`xlsx_read.py`) for the project's data workbooks, standard library only.
- Client profiles (`client_profile.py`, `profile/`): per-client conventions kept outside the skill.
- Gap reports (`gap_report.py`): what the recording needs that the project does not yet have.

### Skill

- Six-phase wizard with phase files under `skills/recording-to-test/phases/`, read when
  the phase starts.
- The wizard reads the project's `.claude/client-profile.md` and follows it within the hard rules.

### Quality

- CI: test workflow `.github/workflows/tests.yml` runs the suite on Linux, macOS and Windows.
- Eval harness `evals/run_evals.py`: checks plan and project values for cases kept outside this repository.
- `ct.py scrub`: a copy of a recording with typed values, names, hosts, ids and dates replaced, for private
  fixtures; narration transcripts are kept scrubbed.
