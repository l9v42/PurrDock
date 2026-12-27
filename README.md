<div align="center">

# PurrDock

**Run local models. Review code changes. Keep your workspace on your computer.**

**[Windows setup](https://github.com/l9v42/PurrDock/releases/download/v0.2.0/PurrDock-windows-x64-setup.exe)** · [Windows ZIP](https://github.com/l9v42/PurrDock/releases/download/v0.2.0/PurrDock-windows-x64.zip) · [Apple silicon](https://github.com/l9v42/PurrDock/releases/download/v0.2.0/PurrDock-macos-arm64.zip) · [Mac Intel](https://github.com/l9v42/PurrDock/releases/download/v0.2.0/PurrDock-macos-x64.zip) · [Linux x64](https://github.com/l9v42/PurrDock/releases/download/v0.2.0/PurrDock-linux-x64.tar.gz)

[Preview 0.2.0 · Checksums and installation notes](https://github.com/l9v42/PurrDock/releases/tag/v0.2.0) · Unsigned builds

[Releases](https://github.com/l9v42/PurrDock/releases) · [Community Workshop](#community-workshop) · [Discussions](https://github.com/l9v42/PurrDock/discussions) · [Report an issue](https://github.com/l9v42/PurrDock/issues/new)

[![Watch the PurrDock launch film](media/preview.gif)](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Launch.mp4)

**[Watch the 90-second film with sound · English · 1080p](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Launch.mp4)**

</div>

## From the first launch to your first project

| ![The PurrDock Windows installer](media/installer.png) | ![Chat and Code in the desktop app](media/code.png) |
|:---|:---|
| **Choose a location** · The Windows installer offers desktop and Start menu shortcuts. | **Change modes** · Move between Chat and Code. Projects keep separate conversation histories. |

## Take a tour

| [![Play the product tour](media/tour.png)](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Tour.mp4) | [![Play the Workshop tour](media/workshop.png)](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Workshop.mp4) |
|:---|:---|
| **[Meet PurrDock · 43 seconds](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Tour.mp4)** | **[Coding with Workshop · 46 seconds](https://github.com/l9v42/PurrDock/releases/download/tours/PurrDock-Workshop.mp4)** |
| Find a model, connect a local server and adjust reasoning. | Choose a project, set boundaries and review a proposed change. |

Both MP4 tours have English narration and captions. The demonstrations use example chats, projects and resource readings.

## Start with your hardware

Open **Library → Discover models** to compare memory estimates, select a drive and inspect a source before downloading. Already have a collection? Use **Add folder** to register files in place. Model weights stay separate from the desktop app.

![Choosing a disk while reserving space for active transfers](media/storage.png)

PurrDock compares local drives, checks available space and reserves room for running downloads. Linked folders are rescanned when you open Library. Each multi-part model stays together.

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

**PawSpace** separates a configured WSL virtual desktop from optional Windows controls. Opening a supported app or sharing a supported window requires approval. The VirtualBox manager is separate. It requires VirtualBox and an Ubuntu installation image. You finish guest setup yourself. Save and resume the dedicated machine without copying account details into PurrDock.

## About this repository

This is the public home for product information, releases, feedback and community skills. The desktop implementation is maintained privately. Please report issues with a small reproducible example, OS, engine version and model format. Never attach raw logs, private prompts, credentials or personal files.
