# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse as a polished, accessible static dashboard that helps contributors scan active projects, owners, status, recent activity, priority or risk, and a concise project summary. Follow the repository's Orchestrator → Planner → specialist workflow: the Orchestrator coordinates non-overlapping assignments, the Designer owns visual and accessibility decisions, and the Coder implements the runnable app. Keep the deliverable to the three `app/` files and the VS Code launch configuration; do not introduce a framework or dependencies unless implementation proves one is necessary.

## Ordered implementation steps

1. **Confirm the plan and task contract — Planner / Orchestrator**
   - Use this plan and `.github/project-pulse-brief.md` as the implementation contract.
   - Confirm file ownership and the shared markup/CSS hooks before delegating.
   - **Assignments:** no implementation files; the Planner does not write code.
   - **Depends on:** none.

2. **Implement data and dashboard markup — Coder**
   - Create `app/project-data.json` with a top-level `projects` array and realistic sample projects. Each project must include `name`, `owner`, `status`, `recentActivity`, and `priority`; include a concise `summary` to satisfy the contributor-friendly summary requirement.
   - Create `app/index.html` with the exact title “Project Pulse,” a semantic page structure, a reference to `styles.css`, and a reference to `project-data.json`. Render each project as a visible card using the shared `.project-card` hook. Show the required project fields, including recent activity and priority/risk.
   - Keep behavior simple and deterministic. If client-side loading is used, provide a useful loading, empty, and failure state rather than leaving a blank dashboard.
   - **Assignments:** `app/index.html`, `app/project-data.json`.
   - **Depends on:** step 1 and agreement on the markup/CSS hook contract with the Designer.

3. **Create the visual design — Designer**
   - Create `app/styles.css` for the dashboard's hierarchy, card layout, typography, spacing, status badges, priority/risk treatment, and responsive behavior.
   - Include `.dashboard` and `.project-card` selectors. Maintain clear contrast, keyboard-visible focus where interactive elements exist, readable text, and a usable narrow-screen layout. Use decorative effects such as rounded corners and shadows only where they support clarity.
   - **Assignment:** `app/styles.css`.
   - **Depends on:** step 1 and the shared hook contract; may run in parallel with step 2 after that contract is agreed.

4. **Add the runnable preview configuration — Coder**
   - Create `.vscode/launch.json` as strict JSON with no comments. Add the configuration named **Run Project Pulse Dashboard**.
   - Serve from `${workspaceFolder}/app` using `python3 -m http.server 5500`, and configure `serverReadyAction` to open `http://localhost:%s/index.html` so the browser opens the dashboard instead of the directory listing.
   - **Assignment:** `.vscode/launch.json`.
   - **Depends on:** step 1; can run in parallel with steps 2 and 3 because its file scope is separate.

5. **Integrate and validate — Orchestrator, with Coder and Designer as needed**
   - Check the HTML hooks match the stylesheet and cards display the data fields.
   - Run the focused validations below, then launch the preview and verify its browser output.
   - **Assignments:** review only; any fixes return to the owning specialist and stay in that specialist's assigned file scope.
   - **Depends on:** steps 2, 3, and 4.

## File assignments

| File | Owner | Planned responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Semantic dashboard shell, exact page title, stylesheet/data references, project-card rendering, and useful loading/empty/error states if data is loaded dynamically. |
| `app/styles.css` | Designer | Responsive visual design, accessible hierarchy and contrast, `.dashboard` and `.project-card` hooks, badges, spacing, and card styling. |
| `app/project-data.json` | Coder | Valid JSON with a top-level `projects` array; every project has `name`, `owner`, `status`, `recentActivity`, and `priority`, plus a concise `summary`. |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration named **Run Project Pulse Dashboard**, serving the `app/` working directory and opening `index.html`. |

## Dependencies and work ordering

- Steps 1–4 follow the ordered setup above; step 5 is an integration gate and must wait for all implementation outputs.
- Steps 2 and 3 have distinct file ownership and can run **in parallel** once the Orchestrator agrees with both specialists on shared hooks (`.dashboard` and `.project-card`) and the intended card content.
- Step 4 can run **in parallel** with steps 2 and 3 because `.vscode/launch.json` does not overlap their files.
- The project data and markup are conceptually coupled: the Coder should coordinate the required JSON fields with the rendering logic and ensure every field used by the UI has a corresponding source value.
- Final browser verification must run **sequentially after** the app files and launch configuration are complete. Any integration fixes must be assigned to the appropriate owner before repeating validation.

## Separate specialist responsibilities

- **Designer:** owns `app/styles.css`; decides the visual hierarchy, accessible presentation, responsive layout, card and badge treatment, and communicates the selectors/content assumptions the Coder must honor. Does not implement app logic or change Coder-owned files.
- **Coder:** owns `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; implements the static dashboard content/data and runnable preview, uses the agreed styling hooks, and validates implementation behavior. Does not change the design-only stylesheet unless explicitly reassigned.
- **Planner:** researches requirements and dependencies, surfaces risks, and maintains this implementation plan; does not write implementation code.
- **Orchestrator:** delegates bounded, non-overlapping scopes, sequences dependent work, resolves handoffs, and verifies the integrated result without taking over specialist implementation.

## Edge cases and open questions

- Handle a missing, empty, or malformed `projects` array and unavailable JSON fetches with a clear empty or error message if the page loads data dynamically.
- Keep status and priority/risk legible and distinguishable without relying on color alone; allow long project names, summaries, owner names, and recent-activity text to wrap without breaking the card layout.
- Use representative sample data with consistent status/priority values. The brief does not define an allowed status or priority vocabulary, so the Coder should choose a small, consistent set and the Orchestrator should check that the visual treatment covers it.
- The brief does not specify a project count, real project records, exact summary length, or a filtering/sorting interaction. Use a small set of illustrative projects; do not add filtering or sorting unless separately requested.
- The repository does not establish a frontend framework or package-based app runner. Prefer the specified Python static server; confirm the local browser/debug adapter supports the planned launch configuration before relying on an adapter-specific field.

## Validation expectations

- Confirm all four assigned paths exist and have the expected file ownership/content.
- Parse `app/project-data.json` and `.vscode/launch.json` as strict JSON; check the top-level `projects` array and required fields on every project.
- Review `app/index.html` for the exact “Project Pulse” title, `styles.css` and `project-data.json` references, visible `.project-card` items, and display of each required project field.
- Review `app/styles.css` for `.dashboard`, `.project-card`, readable status/priority treatments, responsive layout, and accessible contrast/focus behavior where relevant.
- Start **Run Project Pulse Dashboard** and verify it serves from `app/`, opens `http://localhost:5500/index.html`, and shows the dashboard rather than a directory listing. Check a narrow viewport and any applicable empty/failure state.
- Run `scripts/validate-exercise.sh` as a repository-level check after implementation; this plan alone does not constitute a dashboard implementation or browser validation.
