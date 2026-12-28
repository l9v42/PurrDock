<div align="center">

<img src="media/cat.png" width="92" alt="Tommy, the PurrDock companion">

# PurrDock

**Run a local model. Give it a project. See exactly what changed.**

[Download the preview](#download-purrdock) · [▶ Watch the 80-second tour](https://l9v42.github.io/PurrDock/) · [Find a skill](#skills-from-github) · [Join the discussion](https://github.com/l9v42/PurrDock/discussions)

[![Play the 80-second PurrDock desktop tour](media/poster-0.3.0.jpg)](https://l9v42.github.io/PurrDock/)

[Setup · 0:04](https://l9v42.github.io/PurrDock/#t=4) &nbsp; [Models · 0:12](https://l9v42.github.io/PurrDock/#t=12) &nbsp; [Reasoning · 0:28](https://l9v42.github.io/PurrDock/#t=28) &nbsp; [Code · 0:44](https://l9v42.github.io/PurrDock/#t=44) &nbsp; [Skills · 1:00](https://l9v42.github.io/PurrDock/#t=60)

</div>

PurrDock brings a model library, a chat and a project editor to one desktop window. Choose a folder, ask a question about its contents, then ask for a change. The conversation keeps the project, the edits and the checks together.

## Download PurrDock

[**Get PurrDock 0.4.2**](https://l9v42.github.io/PurrDock/#downloads) or choose a file below.

| Platform | Installer | Archive |
| --- | --- | --- |
| Windows x64 | [Setup wizard](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-windows-x64-setup.exe) | [ZIP archive](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-windows-x64.zip) |
| macOS · Apple silicon | [Apple silicon PKG](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-macos-arm64.pkg) | [ZIP archive](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-macos-arm64.zip) |
| macOS · Intel | [Intel PKG](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-macos-x64.pkg) | [ZIP archive](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-macos-x64.zip) |
| Ubuntu 24.04 x64 | [DEB package](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-linux-x64.deb) | [Linux tar.gz](https://github.com/l9v42/PurrDock/releases/download/v0.4.2/PurrDock-linux-x64.tar.gz) |

These are unsigned preview builds. The macOS apps have no Apple notarization. Compare your download with its SHA-256 file on the [release page](https://github.com/l9v42/PurrDock/releases/tag/v0.4.2). The Windows installer needs WebView2. Inference engines, weights and optional tools are separate downloads. Availability depends on your platform, hardware and model.

<details>
<summary><strong>Install, update or repair PurrDock</strong></summary>

- **Windows** · Close PurrDock and run the setup wizard. Keep the existing location for updates. Rerunning the same installer repairs missing program files, including `python312.dll`. For the ZIP, extract the entire folder before opening `PurrDock.exe`. The `_internal` folder must stay beside it.
- **Mac** · In **About This Mac**, look for **Chip** (Apple silicon) or **Processor** (Intel). The matching PKG installs PurrDock in Applications. macOS may block this unsigned preview.
- **Ubuntu 24.04** · From the directory containing the DEB, run `sudo apt install ./PurrDock-linux-x64.deb`. Open PurrDock from Applications or run `purrdock` in a desktop terminal.

To check a download, compare its SHA-256 with the matching `.sha256` file from the [release](https://github.com/l9v42/PurrDock/releases/tag/v0.4.2). Use `Get-FileHash` in Windows PowerShell, `shasum -a 256` on macOS or `sha256sum` on Ubuntu, followed by the filename.

</details>

## Start with a model

1. Open **Library**. Register a model you already have, browse Hugging Face or connect a local server. Check the engine, file format and free space before downloading. Supported transfers can resume and verify checksums.
2. Start a model. Select the model name below the message box to change reasoning or review the context window. The maximum a model supports can exceed what fits on your computer. Long context takes more time and memory.
3. Type your request. In **Auto**, a text request can start the selected model once enough memory is available. You can cancel a queued message without losing the draft. Expand the live monitor to see speed, first token, memory and elapsed time. An ≈ marks an estimate. Use **Updates** to check available versions of the app and supported engines.

| [![PurrDock in the light theme](media/finish-0.3.0.png)](media/finish-0.3.0.png) | [![PurrDock in the night theme](media/ready-0.3.0.png)](media/ready-0.3.0.png) |
| --- | --- |
| **Chat** · Write, explain a topic or attach an image with a vision model. | **Your workspace** · Switch themes and use English, French or Romanian. |

## From a request to a file

Use **Chat** or **Code** with an existing folder or clone a GitHub repository locally. In **Auto**, a request for a new program can start a project on your Desktop. Stay in the same conversation for follow-up edits. To try a change separately, isolate the latest commit of a supported repository. The copy leaves your uncommitted changes behind and has no remote.

Try these messages in order with a compatible local model.

> Create a Python file named timer.py with a function that formats seconds as minutes and seconds. Check its syntax.

> Read timer.py and change that function to support hours. Keep the existing function name.

Open **Tool calls** to see what the agent read, wrote and checked. Inspect the result in **Editor**. To verify the behavior, ask for a test and run it in a trusted project.

> Add a test for 3,661 seconds and run the tests.

You can also ask for two independent reviews. The local model looks for logic errors and missing test cases in separate passes. In either mode, direct requests to run a supported project script or test suite can work with the model stopped or loading. The transcript shows the command result, including failures. Stop an active task from the conversation.

| [![PurrDock showing the verified write and Python syntax check](media/changes-0.3.0.png)](media/changes-0.3.0.png) | [![The saved timer.py open in the built-in editor](media/editor-0.3.0.png)](media/editor-0.3.0.png) |
| --- | --- |
| **Trace the work** · Expand each step, including failed attempts. | **Inspect the result** · Read, search and edit the project in place. |

### Try a note on Windows

With desktop controls enabled, ask “Open Notepad and write a short poem about the hills of Moldova.” The conversation shows the saved file and whether PurrDock could confirm the editor opened it. Follow up with “Add a final stanza to the poem” in the same conversation. If you have saved your own edits, reload the changed note first.

To save an exact line without a model, try “Open Notepad and write exactly « The train leaves at eight. »” The activity meter shows the time spent on local actions.

### Choose how the agent works

| Mode | Behavior |
| --- | --- |
| Answer | Reply without taking actions. |
| Plan | Read the project and propose a plan without changing files. |
| Review | Ask before applying eligible changes. |
| Auto | Run enabled tools, including eligible edits and checks, without a prompt for each step. |

Use Auto only in projects you trust. Project tests can execute code with your account's permissions. Windows controls and VirtualBox require separate setup. Multiple model reviews run sequentially on the active model. The `/persistent` command increases the step budget for a longer request.

<details>
<summary>Local engines, server connections and OpenCode</summary>

Open **Engines** to see installed versions, model formats and startup controls. On Windows, the catalog covers Basalt, Colibri, llama.cpp, Swift, Ollama, KoboldCpp, Lemonade, LocalAI, llamafile and mistral.rs. Availability varies by platform and hardware. Swift is experimental and needs compatible RadixArk weights. Keep .basalt files on Basalt. Model loading shows the current stage and a percentage when the engine reports one.

You can also connect an existing local endpoint such as LM Studio. Connected servers begin in chat mode. Only enable project access for a server you trust. A local endpoint may forward requests elsewhere.

On Windows, install [OpenCode](https://opencode.ai/docs/) from **Updates** or use a compatible installation. With a PurrDock-managed Basalt model, both modes automatically send eligible text tasks to OpenCode. The Swift adapter also has an experimental OpenCode connection. It works in a temporary project copy of up to 5 MiB. PurrDock checks the proposed edits, saves backups and reads the files back. The built-in tools handle supported program launches, tests, documents and desktop actions. The activity log identifies which tools ran.

</details>

## Skills from GitHub

[![Searching for a skill in the GitHub gallery](media/skills-0.3.0.png)](media/skills-0.3.0.png)

Open **Skills** from the sidebar or the message box. The included selection has 18 skills, with six from [Matt Pocock](https://github.com/mattpocock/skills). The GitHub tab starts with 42 entries. Search public repositories by keyword, repository name or GitHub link.

Read the instructions and the license before you install a skill. In the message box, choose **Skills** to search and apply one to a request. Look for its name on the reply. Uninstall a local import from the library or restore it later with activation turned off. Built-in skills can be disabled. A skill cannot grant permissions. Upstream scripts and companion files are excluded, so some third-party skills have limited functionality. In **Updates**, compare changes before updating a skill or restoring an earlier copy. Star ratings stay local.

[Propose a skill](https://github.com/l9v42/PurrDock/issues/new?template=skill.yml) · [Vote on proposals](https://github.com/l9v42/PurrDock/issues?q=is%3Aissue+label%3Askill) · [See the reviewed list](workshop.json)

## About this preview

The [tour](https://l9v42.github.io/PurrDock/) follows a real Windows session using a demo project and a local Qwen model. Some waits are shortened. The numbers shown describe that run. The [video](https://l9v42.github.io/PurrDock/media/PurrDock-0.3.0.mp4) and [English captions](media/PurrDock-0.3.0.en.vtt) are in this repository.

The desktop implementation is maintained privately. This repository is for releases, documentation, media and community contributions. Web lookups, model discovery, skill searches and update checks contact external services.

[Report a problem](https://github.com/l9v42/PurrDock/issues/new) with your OS, engine, model format and steps to reproduce it. Remove personal paths, credentials and private content before posting.
