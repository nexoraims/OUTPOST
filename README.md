# OUTPOST — Junior Astronaut Mission Trainer

**Build a space base. Manage resources. Keep your crew safe.**

OUTPOST is a 3D educational resource-management game developed for the NASA Space Apps Challenge. Take command of a base on the Moon or Mars and balance power, water, oxygen and food while caring for your astronauts.

> **Play online:** https://jibrankhanse.github.io/Outpost-by-Nexora.IMS/

## Your mission

Build a base that can support its crew. Expand production, store supplies for nighttime, and respond to shortages and hazards. Each decision affects the other systems: a water supply is only useful if you have enough power to operate the equipment that uses it.

Missions are open-ended, with no fixed 30-day deadline. A mission fails when no astronauts remain.

## Features

- **Two destinations:** Moon and Mars environments with different resource and oxygen-production requirements.
- **3D base building:** choose a structure and tap or click a valid location to build.
- **Connected resources:** manage production, consumption and storage.
- **Crew management:** see each astronaut's role, current task and health.
- **Research:** improve the systems supporting your base.
- **Day and night:** prepare reserves as solar power availability changes.
- **Short guided actions:** learn the essentials by building and seeing the results.
- **Desktop and mobile layouts:** play using a mouse or touch controls.

## Get started

1. Open the game in a modern browser with WebGL support.
2. Choose the Moon or Mars and start a new mission.
3. Read your short mission briefing and follow the first building prompts.
4. Build essential production facilities and watch the resource indicators.
5. Keep your crew healthy and expand when your supplies can support it.

### Run locally

1. Download this repository using **Code → Download ZIP**.
2. Extract the ZIP file.
3. Open `outpost-v6.html` in your browser. If the published copy is named `index.html`, open that file instead.

No build step or package installation is required for the HTML version. If your browser restricts local-file features, serve the folder through a local web server or use the hosted version.

Progress is saved using browser local storage when available. Saves are specific to the browser and site; clearing site data can remove them.

### Publish with GitHub Pages

Use a copy of the version you want to publish as `index.html` in the folder served by GitHub Pages. Add the resulting playable URL at the top of this README. A repository file link displays the source; the Pages URL runs the game.

## What players learn

| Concept | In-game experience |
| --- | --- |
| Resource management | Balance production and consumption before supplies run out. |
| Connected life-support systems | See how power, water and oxygen production depend on one another. |
| Planning ahead | Store resources and prepare for nighttime and disruptions. |
| Living off the land | Use local resources to help sustain a base. |
| Moon and Mars differences | Adapt base systems to different environments. |
| Decision-making | Weigh expansion against the needs of the existing crew. |

These are intended learning opportunities, not measured learning outcomes. OUTPOST simplifies science for gameplay and is not an engineering simulator or professional astronaut training tool.

## NASA resources

NASA mission information and educational resources inform the game's concepts. These references are not live data feeds, and gameplay terrain, production rates and event timing are simplified.

| Resource | Connection to OUTPOST |
| --- | --- |
| [LCROSS](https://science.nasa.gov/mission/lcross/) | Evidence of water ice in lunar polar environments. |
| [MOXIE](https://www.nasa.gov/space-technology-mission-directorate/tdm/mars-oxygen-in-situ-resource-utilization-experiment-moxie/) | Producing oxygen from the Martian atmosphere. |
| [Environmental Control and Life Support Systems](https://www.nasa.gov/reference/environmental-control-and-life-support-systems-eclss/) | Water, oxygen and astronaut life support. |
| [Mars Facts](https://science.nasa.gov/resource/mars-quick-facts/) | Environmental context for Mars gameplay. |
| [Growing Plants in Space](https://www.nasa.gov/exploration-research-and-technology/growing-plants-in-space/) | Space agriculture and food production. |

Additional scientific context and credits are available inside the game.

## Technology

- **HTML and CSS** for the interface and responsive layout.
- **JavaScript** for gameplay, simulation and interaction.
- **Three.js** for 3D rendering and procedural models.
- **Browser local storage** for saved progress and preferences.

The browser game is packaged in a self-contained HTML file. A native Windows installer or executable is not included in this folder.

## Project files

| File | Purpose |
| --- | --- |

| `index.html` | browser-game |
| `OUTPOST — Junior Astronaut Mission Trainer.pptx` | Project presentation. |
| `README.md` | Project overview and launch instructions. |

If you upload only the newer game as `index.html`, update this table to match your repository.

## Team and credits

- **Team:** Nexora
- **Challenge:** Junior Astronaut Mission Trainer — NASA Space Apps Challenge
- **AI assistance:** Claude assisted with the original code, procedural models, sounds and voice lines. ChatGPT/Codex assisted with subsequent gameplay, interface and documentation revisions. The team reviewed and refined the work.
- **3D library:** Three.js; retain the applicable MIT licence and copyright notice.

OUTPOST is an independent project and is not affiliated with or endorsed by NASA.

## Status and feedback

OUTPOST is a hackathon prototype. Browser and device performance may vary; cross-device compatibility has not been comprehensively certified.

To report a problem, open a GitHub issue with the game version, browser, device, steps to reproduce it, and a screenshot if useful. Suggestions that make the game clearer and more engaging for younger players are welcome.


<!-- Before publishing: add the playable and presentation URLs, complete team details, confirm the licence, and update the file table to match the uploaded repository. Add actual gameplay screenshots if available. -->
