# Advent of Agents

Four weeks beyond prompt. One topic a day, each with animations, think-first questions and hands-on problems.

| Day | Topic | Status |
|---|---|---|
| 01 | Docker Sandboxes | Ready |
| 02 | | Coming soon |
| 03 | | Coming soon |
| 04 | | Coming soon |

## View it

Open `index.html` in a browser. There is no build step and nothing to install. The page loads its fonts from Google Fonts and works without them.

The sidebar switches between days. The address bar follows (`#day-01` to `#day-04`), so a day can be linked directly.

## Day 01: Docker Sandboxes

- Links to Docker's documentation.
- Five looping animations: isolation, network proxy, workspace modes, secrets, MCP.
- Eight questions with answers.
- Four problems with step-by-step commands: workspace, network, secrets, MCP and shared skills.

Reading aids: light, dark or automatic theme; foldable questions and problems; a checkbox on every step and an "understood" mark on every question, with progress saved in your browser (nothing is sent anywhere); a reading bar, section highlight and back-to-top button.

Commands were written against `sbx` v0.54.0. Kits, environment files and skills are marked experimental by Docker, so they may change.

## Add a day

1. In `index.html`, replace the `soon-view` block for that day with a `day-view` block that has the same `id` (for example `day-02`).
2. In the sidebar, remove the `soon` class from its `dayitem` link and set the title in place of "Coming soon".
3. Add the day to the `names` object in the script at the bottom of the file.
