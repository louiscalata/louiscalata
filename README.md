# Louis Calata

I build tools that keep AI on machines you can touch. I came to software from professional kitchens in San Francisco, and I'm moving into AI infrastructure and developer tooling.

**Studio:** [fortheloveof.studio](https://fortheloveof.studio)

## Projects

- **[Nisi](https://github.com/louiscalata/nisi)**: A Node.js library and CLI that takes one coding task through draft, checks, tests, review, and bounded repair, then returns a report. It does not apply the files. Latest release: [v0.3.3](https://github.com/louiscalata/nisi/releases/tag/v0.3.3). In a 12-task pilot with one local model, Nisi matched the output contract on 12/12 tasks versus 6/12 one-shot, tying a handwritten checked loop. The six one-shot misses had the right value without the required wrapper. That is an integration check, not an accuracy estimate.
- **[OPOS GPU Link](https://github.com/louiscalata/opos-gpu-link)**: Ask on an Android phone; a computer GPU answers over USB-C. In the offline quick start, your questions are not sent to a cloud service. I'm scheduled to show it at NVIDIA Dev Show and Tell in San Francisco on December 10, 2026, on a Galaxy Z Flip 6 and an M5 Pro MacBook Pro.
- **[AGIW MCP](https://github.com/louiscalata/agiw-mcp)**: A local MCP server that checks whether your machine is ready and can run one Nisi coding task on models you already have, without reading or writing your project. Remote advice is consent-gated. Latest release: [v0.2.0](https://github.com/louiscalata/agiw-mcp/releases/tag/v0.2.0).
- **[AGIW Suite](https://github.com/louiscalata/agiw-suite)**: A Mac menu-bar monitor for local models: activity, memory pressure, and explicit load and unload. The latest download is [v1.1.1](https://github.com/louiscalata/agiw-suite/releases/tag/v1.1.1), Developer ID signed; it is not notarized, so Gatekeeper may block the first open.
- **[Jaryo](https://github.com/louiscalata/jaryo)**: A work-in-progress interface design lab for comparing layouts, typography and controls, saving choices in the browser, and exporting preferences. Choosing an option there does not change the other projects.
- **[Old Phone OS](https://github.com/louiscalata/old-phone-os)**: An experimental Surface Duo 1 interface that shows which simulated tasks its battery rules would pause toward a time you choose. Tasks, calls and texts are simulated; do not rely on it to call for help.

**How I work:** Each of these repositories runs CI on main. The current GPU Link demo builds are not on main yet. I mark unrun checks `NOT_RUN`. I build with coding agents; I decide what to build and what counts as proven.
