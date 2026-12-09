<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Release][release-shield]][release-url]
[![Downloads][downloads-shield]][release-url]
[![Issues][issues-shield]][issues-url]
[![Stars][stars-shield]][stars-url]
![macOS · Apple silicon][platform-shield]
![Early access · free][early-access-shield]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/Wallyliu1111/Demiurge">
    <img src="images/logo.png" alt="Demiurge logo" width="96" height="96">
  </a>

  <h3 align="center">Demiurge</h3>

  <p align="center">
    Different AIs. One project. One team.
    <br />
    <a href="https://github.com/Wallyliu1111/Demiurge/releases/latest"><strong>Download for Mac »</strong></a>
    <br />
    <br />
    <a href="#demo">Watch the demo</a>
    &middot;
    <a href="https://github.com/Wallyliu1111/Demiurge/issues/new?template=bug_report.yml">Report a bug</a>
    &middot;
    <a href="https://github.com/Wallyliu1111/Demiurge/issues/new?template=feature_request.yml">Request a feature</a>
  </p>
</div>

<!-- DEMO VIDEO -->
<a id="demo"></a>

https://github.com/user-attachments/assets/1f3c1a07-3e09-4821-8182-fdc38df61af8

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#updating-and-uninstalling">Updating and uninstalling</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#feedback">Feedback</a></li>
    <li><a href="#privacy">Privacy</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![Demiurge: the overview lists six agents on five CLIs: Claude Code, Codex, Antigravity, Hermes and pi][product-screenshot]](#usage)

Demiurge is a Mac app that turns the coding-agent CLIs on your Mac into one team. You say what the project needs; a Project Agent plans the work as a flow; the app moves the work from stage to stage. You step in only when something needs you.

* **One team, many AIs.** A Main Agent, one Project Agent per project, and Execution Agents. Each agent has its own brain (CLI, model and effort level), its own working folder and its own memory. Demiurge works with Claude Code, Codex, Antigravity, Hermes and pi.
* **Flows the app runs for you.** The Project Agent proposes a flow chart. After you approve it, the app runs each stage, and stages that do not depend on each other run side by side.
* **Needs you.** Questions, approvals, flows waiting for a decision and stuck agents are gathered in one place, grouped by reason. Each card notifies you once.
* **See every agent work.** Each agent has its own terminal or chat page.
* **Keeps going.** When you quit Demiurge, your agents can keep running in the background; when you open it again, it reconnects to them.

Demiurge is in early access: features and screens still change from release to release. See the [changelog](CHANGELOG.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![Electron][Electron-shield]][Electron-url]
* [![React][React-shield]][React-url]
* [![TypeScript][TypeScript-shield]][TypeScript-url]
* [![Rust][Rust-shield]][Rust-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

* A Mac with Apple silicon (M1 or later) running macOS 12 Monterey or later.
* A Google account, to activate your free Demiurge early-access license.
* At least one of these agent CLIs, installed and signed in with your own account. Model usage is billed by your own plan with each provider; Demiurge never handles your model accounts or keys.
  * [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`claude`)
  * [Codex CLI](https://github.com/openai/codex) (`codex`)
  * [Antigravity](https://antigravity.google) (`agy`)
  * [Hermes](https://github.com/NousResearch/hermes-agent) (`hermes`)
  * [pi](https://github.com/earendil-works/pi/tree/main/packages/coding-agent) (`pi`)

The interface follows your Mac's language (English or Traditional Chinese). You can change it in Settings; the new language takes effect after Demiurge restarts.

### Installation

1. Download `Demiurge-<version>-mac-arm64.dmg` from [Releases](https://github.com/Wallyliu1111/Demiurge/releases/latest). A `.sha256` file on the same page lets you check the download:
   ```sh
   shasum -a 256 ~/Downloads/Demiurge-*-mac-arm64.dmg
   ```
2. Open the disk image and drag Demiurge onto Applications.
3. When Demiurge opens for the first time, click **Sign in with Google** to activate your free early-access license, then finish signing in in your browser. Demiurge then asks whether to **Share usage data with the developer** (see [Privacy](#privacy)); click **Continue**.
4. If you have not yet, sign in to your agent CLIs with your own accounts.

### Updating and uninstalling

* **Update:** download the new release and replace `Demiurge.app` in Applications. Your agents and data stay.
* **Where your data is:** the app's database and settings are in `~/Library/Application Support/Demiurge/`; your agents' identities, skills and cloned projects are in `~/Demiurge/`.
* **Uninstall:** move `Demiurge.app` to the Trash. To remove your data too, delete the two folders above. They hold the records of all your agents and cannot be recovered.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE -->
## Usage

1. Start a new chat (⌘N). Under **What are we working on today?**, describe what the project needs, then use **Choose folder** to pick the project's folder.
2. The Project Agent proposes a flow: who does each stage, with which brain, and who hands work to whom. Check the flow chart, then approve it.

   ![Approving a flow: the flow chart on the left, the approval card on the right](images/usage-approve-flow.png)

3. The app runs each stage with the agent and brain the flow names. Here, UI (Claude Code) is done, Test (Antigravity) and Review (Codex) ran side by side, and Deploy (pi) is running.

   ![A running flow: UI, Test and Review are done; Deploy is running](images/usage-flow-running.png)

4. When an agent has a question or needs your approval, it shows up under **Needs you**. Pick an answer with the 1–9 keys.

   ![Needs you: an agent asks which main color to use for dark mode](images/usage-needs-you.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] English interface
- [ ] A redesigned main window
- [x] Builds notarized by Apple, so the first launch needs no Open Anyway step
- [ ] A built-in browser for agents' web work

See the [open issues](https://github.com/Wallyliu1111/Demiurge/issues) for requested features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- FEEDBACK -->
## Feedback

Demiurge's source code is not public, so there are no pull requests. Your feedback still shapes it:

* [Report a bug](https://github.com/Wallyliu1111/Demiurge/issues/new?template=bug_report.yml): include your Demiurge version, macOS version and the CLIs you use.
* [Request a feature](https://github.com/Wallyliu1111/Demiurge/issues/new?template=feature_request.yml).
* Security issues: please do not open a public issue. See [SECURITY.md](SECURITY.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- PRIVACY -->
## Privacy

* Your agents' work stays on your Mac. Demiurge does not collect your conversations, project names, file names or contents, model accounts or keys.
* To keep your Demiurge license active, Demiurge records your Google account id and email, a random install id, the days you open the app and the app version. This counts how many people use Demiurge. The license server does not store your IP address.
* If you keep **Share usage data with the developer** on (it is on by default), Demiurge also sends counts: how long it ran each day, how many agents you started, how often each CLI was used and which pages you opened. You can turn it off any time in **Settings → License & privacy**.
* While agents work, each CLI sends prompts and the file contents it needs to its own provider, under that provider's terms.
* Phone notifications are off by default.

What is kept, for how long, and how to ask for deletion: see the [Privacy Policy](https://taiwansi.org/demiurge/privacy).


<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Demiurge is not open source; use is licensed per Google account. Free during early access. Pricing may change later. Model usage is billed by your own Claude, OpenAI or Google subscription. See the [Terms of Use](LICENSE.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

* Email: [wallyliu0108@gmail.com](mailto:wallyliu0108@gmail.com)
* Discord: [discord.gg/G8gYRp2UxY](https://discord.gg/G8gYRp2UxY)

Project link: [https://github.com/Wallyliu1111/Demiurge](https://github.com/Wallyliu1111/Demiurge)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* [Shields.io](https://shields.io)
* Claude Code, Codex, Antigravity, Hermes and pi are the products and trademarks of their owners. Demiurge is not affiliated with Anthropic, OpenAI or Google.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[release-shield]: https://img.shields.io/github/v/release/Wallyliu1111/Demiurge?style=for-the-badge
[release-url]: https://github.com/Wallyliu1111/Demiurge/releases/latest
[downloads-shield]: https://img.shields.io/github/downloads/Wallyliu1111/Demiurge/total?style=for-the-badge
[issues-shield]: https://img.shields.io/github/issues/Wallyliu1111/Demiurge.svg?style=for-the-badge
[issues-url]: https://github.com/Wallyliu1111/Demiurge/issues
[stars-shield]: https://img.shields.io/github/stars/Wallyliu1111/Demiurge.svg?style=for-the-badge
[stars-url]: https://github.com/Wallyliu1111/Demiurge/stargazers
[platform-shield]: https://img.shields.io/badge/macOS-Apple%20silicon-000000?style=for-the-badge&logo=apple&logoColor=white
[early-access-shield]: https://img.shields.io/badge/early%20access-free-2ea44f?style=for-the-badge
[product-screenshot]: images/screenshot.png
[Electron-shield]: https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white
[Electron-url]: https://www.electronjs.org
[React-shield]: https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB
[React-url]: https://react.dev
[TypeScript-shield]: https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[TypeScript-url]: https://www.typescriptlang.org
[Rust-shield]: https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white
[Rust-url]: https://www.rust-lang.org
