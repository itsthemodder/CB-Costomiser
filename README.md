# CB-Costomiser
A tool built to Easily Change Crusadersbedrock

Costomiser Website
———————————————————
https://itsthemodder.github.io/CB-Costomiser/
——————————————————

Crusadersbedrock [CurseForge]
—————————————————————————————
https://www.curseforge.com/minecraft-bedrock/addons/crusadersbedrock
——————————————————————————————


CrusadersBedrock Customizer Analysis

Purpose: Browser-based tool for configuring and repackaging CrusadersBedrock Behaviour Packs without manually editing JavaScript.

Architecture: Client-side HTML/CSS/JavaScript application.

Core Systems:

- GitHub integration: Fetch latest Behaviour/Resource Packs.
- Pack loader: Upload custom ".mcpack" files.
- ZIP processing: Extract and rebuild packs locally.
- JS parser: Detect script imports and configurable features.
- Feature toggles: Enable/disable selected scripts.
- Builder: Export modified packs as ".mcaddon".
- Pipeline logger: Display build progress.

Documented Script References: 37.

Important Scripts: 
"main.js" (entry point), 
"compat.js" (compatibility), 
"START.js" (welcome GUI), "costomblocks.js" (custom blocks), "WorldEdit.js", 
"Warps.js", 
"cleanup.js".

Strengths: Local processing, GitHub integration, no manual script editing, convenient feature configuration.

Potential Issues:

- Import detection may fail with unusual JavaScript syntax.
- Pack rebuilding must preserve manifests, dependencies and directory structure.
- Compatibility depends on pack structure and Script API version.
- Incorrect dependency removal can break addon functionality.

Overall: Lightweight browser-based addon configuration and packaging system. Its main engineering challenge is reliable JavaScript import analysis and valid Bedrock pack reconstruction.

Inspection Limitation: Public website information was inspected; complete JavaScript implementation, parser correctness and runtime behaviour were not independently audited.

Source: from here only :D
https://github.com/itsthemodder/CB-Costomiser
