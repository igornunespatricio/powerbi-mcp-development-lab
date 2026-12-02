# Power BI Sample Report

This repository contains a Power BI Project (PBIP) with a sample report and its
semantic model. It is intended for report authoring and experimentation with
Power BI and GitHub Copilot.

## What you need

- **Windows and Power BI Desktop** with support for Power BI Project files.
  Use Desktop to open, interact with, and preview the report.
- **Git** to clone the repository and manage changes to the report and model.
- **GitHub Copilot** for agent-assisted development. The project includes
  Copilot skills under `.github/skills/` to guide report and semantic-model
  work.

**Node.js and npm are needed if your development setup launches the
Power BI MCP server locally.** They are not needed just to open the PBIP in
Power BI Desktop. The project `.mcp.json` configures Copilot to launch
`@microsoft/powerbi-modeling-mcp` with `npx`; the server package is fetched from
npm and is not included in this repository. There is no `package.json` because
the repository itself is not a Node.js application. The required Node.js
version depends on the MCP server. Copilot must trust the project folder before
it will load the workspace MCP config.

A Power BI Service or Microsoft Fabric account is only needed if you want to
publish or connect the report to online resources. It is not needed to open the
local sample.

## Open the sample

Open `test_mcp.pbip` in Power BI Desktop. The report definition is in
`test_mcp.Report/`, and its associated semantic model is in
`test_mcp.SemanticModel/`. The sample data is defined in the model, so no
external data files or credentials are needed to explore the current sample.

## Sample report and design reference

The sample is a small sales analysis report backed by an illustrative model:
32 sales transactions from January through April in 2024 and 2025, four regions,
four salespeople, and a calendar table. It includes measures for sales, quantity,
and year-over-year comparisons. The report has a **Sales Overview** page with
sales trends, regional and salesperson comparisons, and year/region slicers.
There is also a second page (`Página 1`) that can be developed further.

The image below is the design reference in `assets/templates/image.png`, not a
claim that every element shown is already implemented in the sample. It
illustrates a dense retail operations dashboard with a dark navy canvas, bright
cyan/teal highlights, a left navigation/filter rail, KPI cards across the top,
and aligned chart/table panels. Use it as a visual direction when extending the
report; adapt its supply-chain metrics to fields and measures that exist in the
model.

![Power BI dashboard design reference](assets/templates/image.png)

## Develop with the Copilot agent

The project includes these project-local skills:

- **`powerbi-report-cli`** (`.github/skills/powerbi-report-cli/`) — report
  planning, design, PBIR/PBIP authoring, preview, and report lifecycle guidance.
- **`semantic-model-authoring`**
  (`.github/skills/semantic-model-authoring/`) — semantic model, relationship,
  measure, and DAX guidance.

Start Copilot from this repository so it can discover the project skills. Ask
for one focused change at a time, such as refining the Sales Overview layout,
adding a measure, or building out the second page. For model changes, describe
the desired business definition and how it should behave under filters; for
report changes, specify the question the visual should answer and the relevant
fields.

Review the agent's diff, open the PBIP in Power BI Desktop, and verify that
visuals, calculations, and interactions behave as intended. Keep changes local
until you explicitly choose to publish them.

## Possible next improvements

- Replace or expand the small illustrative dataset with representative,
  refreshable source data.
- Add product/category and order/profit/returns data before building the
  additional KPIs shown in the design reference.
- Develop the second page, clarify its purpose, and localize its title
  consistently with the rest of the report.
- Improve accessibility with clear titles, readable contrast, keyboard-friendly
  navigation, and meaningful alt text.
- Add model/report validation and a repeatable preview workflow before changes
  are shared or published.
