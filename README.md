<div align="center">

<img src="media/cat.png" width="104" alt="Tommy waving from behind a laptop">

# PurrDock

**One workspace for local models, conversations and code.**

[Watch the 80-second film](https://l9v42.github.io/PurrDock/) · [Get the desktop preview](https://github.com/l9v42/PurrDock/releases/tag/v0.2.5) · [Community skills](#community-skills) · [Discussions](https://github.com/l9v42/PurrDock/discussions)

[![Play the narrated PurrDock tour in your browser](media/poster.jpg)](https://l9v42.github.io/PurrDock/)

[Watch with English captions](https://l9v42.github.io/PurrDock/) · [Video file in this repository](media/PurrDock-0.2.4.mp4)

</div>

## Download the desktop preview

| Platform | Version 0.2.5 |
| --- | --- |
| Windows x64 | [Setup wizard](https://github.com/l9v42/PurrDock/releases/download/v0.2.5/PurrDock-windows-x64-setup.exe) or [portable ZIP](https://github.com/l9v42/PurrDock/releases/download/v0.2.5/PurrDock-windows-x64.zip) |
| macOS | [Apple silicon](https://github.com/l9v42/PurrDock/releases/download/v0.2.5/PurrDock-macos-arm64.zip) or [Intel](https://github.com/l9v42/PurrDock/releases/download/v0.2.5/PurrDock-macos-x64.zip) |
| Linux x64 | [Compressed archive](https://github.com/l9v42/PurrDock/releases/download/v0.2.5/PurrDock-linux-x64.tar.gz) |

These preview builds are unsigned. The macOS apps are not notarized. Compare your download with the matching SHA-256 file on the [release page](https://github.com/l9v42/PurrDock/releases/tag/v0.2.5). Model weights and inference engines are separate downloads. Platform and GPU support vary by engine.

## Your first conversation

![PurrDock in English, with the local project picker and Web switch](media/home.jpg)

1. Choose a compatible engine during setup or open **Library** to connect to a local server. PurrDock supports Basalt, Colibri and llama.cpp where available, plus compatible local OpenAI endpoints.
2. Register a model you already have or compare models and disk space in **Discover models**. Start the selected model.
3. Use **+** for an image, up to eight UTF-8 documents or a project folder. Use **Choose a project** to create a workspace or clone a GitHub repository locally with Git. Cloning never pushes your changes.
4. Type the request in your own words. Try *Create a website about Moldova on my desktop*. PurrDock creates a fresh folder, writes the page and reads it back. In **Code**, pick a project and try *Create a browser game with moving targets*. PurrDock saves a new HTML file in that project. If the name is taken, it adds a number. Opening the folder and running the result are separate actions.

| ![Selecting an existing project or starting a new one](media/projects.jpg) | ![PurrDock in the night theme](media/night.jpg) |
| --- | --- |
| **Separate projects** keep their own conversations and drafts. | **Day and night** themes, an animated companion and English, French and Romanian controls. |

## See what the model actually did

Expand the live monitor to see generation speed, first token, elapsed time, RAM, VRAM and processor usage. A leading ≈ marks an estimate. Open the file preview during a build to see the streamed output. File verification compares the bytes on disk with the generated document. It does not test the generated program.

Use a local model with tool support. Ask it to read a file, inspect a project or check a change. Expand **Tool calls** to see actions, paths, outcomes and timings. Desktop file access is scoped to the current request. A project folder is read on demand. Proposed edits and project checks need your approval. Running a check can execute project code with your account's permissions.

For a longer task, type **/persistent** followed by the goal and review the step limit. Windows control is optional and limited to supported actions. VirtualBox requires its own installation and a guest image. A virtual machine request opens setup for review.

Use **Web** for the current conversation or explicitly ask for a web search. Searches send the individual query to Bing. Reading a public URL contacts the destination. Model downloads, GitHub actions and connected endpoints can also use the network.

## Community skills

![Optional skills with author and category filters](media/skills.jpg)

[Propose a skill](https://github.com/l9v42/PurrDock/issues/new?template=skill.yml) · [Browse proposals](https://github.com/l9v42/PurrDock/issues?q=is%3Aissue+label%3Askill) · [Read the reviewed catalog](workshop.json)

The local selection has 18 skills, including six from [Matt Pocock’s collection](https://github.com/mattpocock/skills/tree/688f28b1fffc493a91d0d92f4a41ec1a8a853194). The GitHub catalog starts with six PurrDock guides. A bundled copy keeps those guides available offline.

Preview a skill, install it, then enable it in your local library. Skills add instructions and cannot grant permissions. One-to-five-star ratings stay local. Vote on community proposals with a 👍 on GitHub. Maintainers review a snapshot before including it in the catalog.

## About this repository

The desktop implementation is maintained privately. This repository hosts downloads, documentation, the film and community contributions. The film shows version 0.2.4 with demonstration data and a rendered installer sequence. Example performance readings are illustrative.

[Report a problem](https://github.com/l9v42/PurrDock/issues/new) with your OS, engine, model format and steps to reproduce it. Please remove private paths, credentials, personal conversations and sensitive files.
