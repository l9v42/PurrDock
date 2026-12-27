<div align="center">

# PurrDock

**Run local models. Review code changes. Keep your workspace on your computer.**

[Releases](https://github.com/l9v42/PurrDock/releases) · [Community Workshop](#community-workshop) · [Discussions](https://github.com/l9v42/PurrDock/discussions) · [Report an issue](https://github.com/l9v42/PurrDock/issues/new)

![PurrDock desktop with its animated cat companion and a sample local model](media/desktop.png)

</div>

## Take a tour

| [![Play the product tour](media/tour.png)](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Tour.mp4) | [![Play the Workshop tour](media/workshop.png)](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Workshop.mp4) |
|:---|:---|
| **[Meet PurrDock · 43 seconds](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Tour.mp4)** | **[Coding with Workshop · 46 seconds](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Workshop.mp4)** |
| Find a model, connect a local server and adjust reasoning. | Choose a project, set boundaries and review a proposed change. |

Both MP4 tours have English narration and captions. The demonstrations use example chats, projects and resource readings.

## Start with your hardware

Open **Library → Discover models** to compare memory estimates, select a drive and inspect a source before downloading. Already have a collection? Use **Add folder** to register files in place. Model weights stay separate from the desktop app.

| ![Model discovery and estimated memory fit](media/models.png) | ![Reasoning and generation settings](media/reasoning.png) |
|:---|:---|
| **Model discovery** · Browse curated choices offline or explicitly search Hugging Face for single-file GGUF models. | **Generation presets** · Save reasoning effort, output limits, sampling and instructions. Support varies by engine. |

- Choose English, French or Romanian. Tommy, the desktop cat, can be animated, still or hidden.
- Run compatible models with llama.cpp, Basalt or Colibri. Engine installation depends on the platform and GPU.
- Connect to a local OpenAI-compatible endpoint, including Ollama, LM Studio or Swift V2. Connected services may send data outside your computer. Choose a server you trust.
- Check time to first text and overall throughput in **Performance**. Fit estimates do not guarantee loading or speed.

## Community Workshop

![The skill gallery with author names and category filters](media/skills.png)

**[Propose a skill](https://github.com/l9v42/PurrDock/issues/new?template=skill.yml)** · **[Browse and vote](https://github.com/l9v42/PurrDock/issues?q=is%3Aissue+label%3Askill)**

1. Share plain-text instructions and a small example. Remove personal data before posting.
2. Add a 👍 reaction to a proposal you find useful. Public votes are separate from private one-to-five-star ratings in the app.
3. The maintainer reviews submissions. Only approved snapshots appear in the in-app community feed. Editing a proposal does not change installed instructions.

The offline gallery includes 18 optional skills across seven categories, including six from [Matt Pocock’s collection](https://github.com/mattpocock/skills/tree/688f28b1fffc493a91d0d92f4a41ec1a8a853194). Preview a skill, install it, then enable it in **Skills & plugins**. Skills do not grant file access.

## Work with a project

![Workshop asking permission for a sample project edit](media/approval.png)

Use a managed engine with tool support. Choose a project, type **/persistent** followed by a task, and review the step limit and permissions. You can pause a mission. Proposed edits require approval. Project checks can run project code with your account's permissions. Use a disposable folder for your first test.

NOCA is optional. Its virtual desktop integration requires a configured Windows WSL environment and a separate sandbox. The app does not set up a virtual machine or give a model unrestricted access to the host.

## About this repository

This is the public home for product information, releases, feedback and community skills. The desktop implementation is maintained privately. Please report issues with a small reproducible example, OS, engine version and model format. Never attach raw logs, private prompts, credentials or personal files.
