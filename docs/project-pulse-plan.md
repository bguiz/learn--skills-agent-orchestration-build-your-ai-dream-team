# Project Pulse implementation plan

## Goal

Build Mona's polished, accessible Project Pulse dashboard as a runnable static application showing multiple projects, their owners, statuses, recent activity, priorities, and contributor-friendly summaries.

## Implementation phases and file assignments

1. **Phase 1: Agree on contracts — Orchestrator, Designer, and Coder**
   - Define the card structure, responsive behavior, accessibility requirements, and shared CSS hooks, including `.dashboard` and `.project-card`.
   - Agree on a JSON structure with a top-level `projects` array and fields for `name`, `owner`, `status`, `recentActivity`, and `priority`. A `summary` field is proposed for contributor-friendly descriptions.

2. **Phase 2: Build the dashboard — Designer and Coder**
   - **Designer — `app/styles.css`:** Create the visual system, responsive layout, readable spacing, project cards, status badges, and priority treatments. Include rounded corners, shadows, clear typography, and the agreed CSS hooks.
   - **Coder — `app/index.html`:** Create semantic dashboard markup titled "Project Pulse", link the stylesheet, load `project-data.json`, and render project cards with the agreed fields. Provide understandable loading, empty, and error states.
   - **Coder — `app/project-data.json`:** Create valid illustrative data for multiple projects using the agreed contract.
   - **Coder — `.vscode/launch.json`:** Create a strict JSON launch configuration named `Run Project Pulse Dashboard`, with `${workspaceFolder}/app` as its working directory. Serve the app, for example with `python3 -m http.server 5500`, and open `http://localhost:5500/index.html` rather than a directory listing. Confirm the selected debugger and server-ready mechanism work in the Codespace.

3. **Phase 3: Integrate and review — Orchestrator, Designer, and Coder**
   - Review the rendered dashboard against the shared contracts. Coder fixes markup and data issues; Designer owns styling changes.
   - Verify the integrated result and report validation outcomes and remaining risks.

## Dependencies and parallel work

- The shared data and CSS contracts must be agreed before implementation.
- `app/index.html` links `app/styles.css` and loads `app/project-data.json`; its markup and rendering must match the stylesheet's class hooks and the data file's schema.
- `.vscode/launch.json` serves the `app/` directory and opens `app/index.html`, which in turn loads the stylesheet and data. End-to-end launch validation therefore requires all three app files.
- After agreement, Designer can work on CSS in parallel with Coder's HTML, data, and launch configuration because their file assignments do not overlap. Coder can sequence their own work as needed.
- Integration, cross-file fixes, and final validation follow implementation. Do not edit the same file concurrently.
- The launch setup depends on an available server and a compatible VS Code debugger; confirm these in the Codespace rather than assuming a Python debugger extension is installed.

## Edge cases and validation

- Handle failed data requests, invalid JSON, missing fields, and an empty projects array with understandable messages. Render data as text rather than injecting untrusted HTML.
- Parse both JSON files, check the project fields, and confirm the HTML references the stylesheet and data file.
- Run the launch configuration and verify it opens `index.html` and loads project data. Check server output and report port conflicts or browser-launch failures; stop the preview server after testing.
- Exercise loading, empty, and failed-data states. Check long text, desktop and narrow layouts, keyboard navigation, contrast, and status and priority labels that do not rely on color alone.
- Check the exercise's workflow requirements as well as actual browser behavior; automated keyphrase checks alone do not prove functionality.

## Open questions

- Will Mona provide authoritative project details, or should the sample data remain illustrative?
- Is the proposed `summary` field appropriate for contributor-friendly descriptions?
- Which debugger is available in the target Codespace for the launch configuration?
