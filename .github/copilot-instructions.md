# Copilot Instructions

## Repository purpose

This repository is a Power BI Project (PBIP) sample, not a conventional application or library. It contains one report and one Import-mode semantic model:

- `test_mcp.pbip` is the project entry point.
- `test_mcp.Report/` contains the PBIR report definition.
- `test_mcp.SemanticModel/` contains the TMDL semantic-model definition.
- `assets/templates/image.png` is a visual design reference; it is not guaranteed to match every existing report element.

Open `test_mcp.pbip` in Power BI Desktop for interactive development and preview.

## Project-specific skills

Use the project-local skills under `.github/skills/` based on intent:

- Use `powerbi-report-cli` for report planning, design, PBIR/PBIP authoring, preview, screenshot review, and Fabric report management.
- Use `semantic-model-authoring` for tables, columns, relationships, measures, DAX, refresh, and semantic-model deployment.
- For report edits, read the selected skill reference before editing. Report authoring is not complete until PBIR validation and rendered screenshot review succeed.
- For semantic-model edits, prefer the registered `powerbi-modeling-mcp` tools. Do not treat TMDL files as the live source of truth while the MCP model is connected.

Do not publish or deploy report/model changes unless the user explicitly requests it.

## Build, validation, and preview commands

There is no `package.json`, application build, unit-test suite, or lint script. Node.js/npm is only needed to launch the workspace MCP server or install the optional report-authoring CLI.

Install and verify the report-authoring CLI:

```powershell
npm install -g @microsoft/powerbi-report-authoring-cli@latest
powerbi-report-author --version
```

Validate the whole report:

```powershell
powerbi-report-author validate "test_mcp.Report"
```

Inventory report pages and visuals:

```powershell
powerbi-report-author preview-pages "test_mcp.Report"
powerbi-report-author preview-visuals "test_mcp.Report"
```

For Desktop preview, open or reload the report only after the CLI status preflight:

```powershell
powerbi-report-author preview "test_mcp.Report" --host desktop --status
powerbi-report-author preview "test_mcp.Report" --host desktop --reload
```

For Desktop screenshot validation:

```powershell
powerbi-report-author preview "test_mcp.Report" --host desktop --screenshot "<validation-directory>" --all-pages
```

Use `--page "<page-id>"` instead of `--all-pages` when a focused change affects only one page. The report's existing page IDs are `132273388bb5872dbf70` and `2c00e2e6f2869611a065`.

There is no separate single-test command: the narrowest validation target is `test_mcp.Report` for the report, and a DAX measure query or MCP metadata operation for model logic. Run validation after every logical report edit batch.

The workspace `.mcp.json` launches `@microsoft/powerbi-modeling-mcp` through `npx -y`. Node.js is also required for direct CLI installation.

## Architecture

`test_mcp.pbip` binds the report folder to `test_mcp.SemanticModel` through `test_mcp.Report/definition.pbir`.

### Semantic model

- The model entry is `test_mcp.SemanticModel/definition/model.tmdl`.
- Table definitions live under `test_mcp.SemanticModel/definition/tables/`.
- Relationships are in `test_mcp.SemanticModel/definition/relationships.tmdl`.
- The model culture is `pt-BR`.
- The sample is an Import-mode star schema:
  - `Sales` is the fact table.
  - `Calendar`, `Region`, and `Sales Person` are dimensions.
  - `Sales` contains inline `DATATABLE` sample data for 2024 and 2025.
  - `Calendar` contains a calculated `CALENDAR` table.
- Existing sales measures include `Total Sales`, `Sales Same Period Last Year`, `Sales YoY Change`, `Sales YoY Change %`, and `Total Quantity Sold`.

When changing model objects, preserve relationship columns and data types, and load the relevant semantic-model-authoring guidelines before DAX or TMDL edits.

### Report

- Report-level settings and theme resources are in `test_mcp.Report/definition/report.json`.
- Page order and the active page are in `test_mcp.Report/definition/pages/pages.json`.
- `Sales Overview` is the active dark-themed sales page at 1920 by 1080.
- `Página 1` is the second, currently basic page.
- Each page is stored by page ID under `test_mcp.Report/definition/pages/<page-id>/`.
- Visual definitions are PBIR JSON under each page's `visuals/<visual-id>/visual.json`.

The Sales Overview includes year and region slicers, sales trend, regional/salesperson comparisons, a pie chart, text, and a pivot table. Preserve visual/query binding names and the report's existing IDs when making focused edits.

## Key editing conventions

- Preserve existing `$schema` URLs and format versions. Do not infer or bump PBIR schema versions; copy the matching existing file pattern and validate with the CLI.
- `pages.json` must keep every page in `pageOrder` and preserve `activePageName` when relevant.
- Page and visual names/IDs are unique identifiers. Use 20 lowercase hex characters for modern visual IDs and 20/24-character page conventions documented by the report-authoring skill.
- Do not hand-author or guess new PBIR schemas. Use `powerbi-report-author` metadata/catalog/formatting surfaces and the project skill references.
- Keep `test_mcp.SemanticModel/` and `test_mcp.Report/` synchronized: report field references must match existing TMDL tables, columns, and measures.
- Do not edit or commit `.pbi/localSettings.json` or `.pbi/cache.abf`; they are local/generated artifacts.
- Keep changes local and on-disk until publishing or deployment is explicitly requested.
