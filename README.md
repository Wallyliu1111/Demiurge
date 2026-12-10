# Demiurge — Different AIs. One project. One team.

The best practice for pstack automation.

**English** · [繁體中文](README.zh-TW.md)

<p align="center">
  <picture>
    <img src="images/screenshot.png" alt="Demiurge: the overview lists six agents on five CLIs: Claude Code, Codex, Antigravity, Hermes and pi">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Wallyliu1111/Demiurge/releases/latest"><img src="https://img.shields.io/github/v/release/Wallyliu1111/Demiurge?style=flat-square&label=release" alt="Latest release"></a>
  <a href="https://docs.taiwansi.org/start/install"><img src="https://img.shields.io/badge/macOS-Apple%20silicon-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS on Apple silicon"></a>
  <a href="https://discord.gg/G8gYRp2UxY"><img src="https://img.shields.io/badge/discord-join-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-Terms%20of%20Use-lightgrey?style=flat-square" alt="License: Terms of Use"></a>
</p>

Demiurge is a Mac app that turns the coding-agent CLIs on your Mac into one team. You say what the project needs; a Project Agent plans the work as a flow; the app moves the work from stage to stage. You step in only when something needs you. Demiurge is in early access: features and screens still change from release to release. See the [changelog](CHANGELOG.md).

**Your models, your accounts.** Demiurge is not a model service. You still sign in to Claude Code, Codex, Antigravity and the other CLIs with your own accounts, and your own subscriptions pay for model use. Your agents' work stays on your Mac. Demiurge does not collect your conversations, project names, file names or contents, model accounts or keys. While agents work, each CLI sends prompts and the file contents it needs to its own provider, under that provider's terms.

**Sign-in and usage data.** The first time you open Demiurge, sign in with Google to activate your free early-access license. This is not a model account. To keep your Demiurge license active, Demiurge records your Google account id and email, a random install id, the days you open the app and the app version. This counts how many people use Demiurge. The license server does not store your IP address. If you keep **Share usage data with the developer** on (it is on by default), Demiurge also sends counts: how long it ran each day, how many agents you started, how often each CLI was used and which pages you opened. You can turn it off any time in **Settings → License & privacy**. Phone notifications are off by default. What is kept, for how long, and how to ask for deletion: see the [Privacy Policy](https://taiwansi.org/demiurge/privacy).

[Website](https://taiwansi.org/demiurge/) · [Docs](https://docs.taiwansi.org/) · [Getting started](https://docs.taiwansi.org/start/install) · [FAQ](https://docs.taiwansi.org/help/faq) · [Discord](https://discord.gg/G8gYRp2UxY)

## Demo video

https://github.com/user-attachments/assets/1f3c1a07-3e09-4821-8182-fdc38df61af8

## Install

You need:

* A Mac with Apple silicon (M1 or later) running macOS 12 Monterey or later.
* A Google account, to activate your free Demiurge early-access license.
* At least one of these agent CLIs, installed and signed in with your own account. Model usage is billed by your own plan with each provider; Demiurge never handles your model accounts or keys.
  * [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`claude`)
  * [Codex CLI](https://github.com/openai/codex) (`codex`)
  * [Antigravity](https://antigravity.google) (`agy`)
  * [Hermes](https://github.com/NousResearch/hermes-agent) (`hermes`)
  * [pi](https://github.com/earendil-works/pi/tree/main/packages/coding-agent) (`pi`)

Then:

1. Download `Demiurge-<version>-mac-arm64.dmg` from [Releases](https://github.com/Wallyliu1111/Demiurge/releases/latest). A `.sha256` file on the same page lets you check the download:
   ```sh
   shasum -a 256 ~/Downloads/Demiurge-*-mac-arm64.dmg
   ```
2. Open the disk image and drag Demiurge onto Applications.

The interface follows your Mac's language (English or Traditional Chinese). You can change it in Settings; the new language takes effect after Demiurge restarts.

More: [Install](https://docs.taiwansi.org/start/install) · [Updating and uninstalling](https://docs.taiwansi.org/start/updating)

## Quick start

1. When Demiurge opens for the first time, click **Sign in with Google** to activate your free early-access license, then finish signing in in your browser. Demiurge then asks whether to **Share usage data with the developer** (see [Privacy and license](https://docs.taiwansi.org/help/privacy-and-license)); click **Continue**.
2. If you have not yet, sign in to your agent CLIs with your own accounts.
3. Start a new chat (⌘N). Under **What are we working on today?**, describe what the project needs, then use **Choose folder** to pick the project's folder.
4. The Project Agent proposes a flow: who does each stage, with which brain, and who hands work to whom. Check the flow chart, then approve it.

   ![Approving a flow: the flow chart on the left, the approval card on the right](images/usage-approve-flow.png)

5. The app runs each stage with the agent and brain the flow names. Here, UI (Claude Code) is done, Test (Antigravity) and Review (Codex) ran side by side, and Deploy (pi) is running.

   ![A running flow: UI, Test and Review are done; Deploy is running](images/usage-flow-running.png)

6. When an agent has a question or needs your approval, it shows up under **Needs you**. Pick an answer with the 1–9 keys.

   ![Needs you: an agent asks which main color to use for dark mode](images/usage-needs-you.png)

Step by step: [Sign in and your license](https://docs.taiwansi.org/start/sign-in) · [Your first project](https://docs.taiwansi.org/start/first-project)

## How it fits together

* **One team, many AIs.** A Main Agent, one Project Agent per project, and Execution Agents. Each agent has its own brain (CLI, model and effort level), its own working folder and its own memory. Demiurge works with Claude Code, Codex, Antigravity, Hermes and pi. See [Agents and roles](https://docs.taiwansi.org/concepts/agents) and [Brains](https://docs.taiwansi.org/concepts/brains).
* **Auto-Swarm.** The Project Agent breaks the work into a flow and delegates each stage to an agent with its own CLI, model and effort level. After you approve the flow, the app runs each stage, and stages that do not depend on each other run side by side. See [Flows and Auto-Swarm](https://docs.taiwansi.org/concepts/flows).
* **pstack, automated.** For projects that ship code, the Project Agent builds the flow from [pstack](https://github.com/cursor/plugins/tree/main/pstack)'s playbooks (feature, bug fix, refactoring, performance), and a different CLI reviews the code before it ships. See [pstack for coding projects](https://docs.taiwansi.org/concepts/pstack).
* **Needs you.** Questions, approvals, flows waiting for a decision and stuck agents are gathered in one place, grouped by reason. Each card notifies you once. See [Needs you](https://docs.taiwansi.org/concepts/needs-you).
* **See every agent work.** Each agent has its own terminal or chat page.
* **Keeps going.** When you quit Demiurge, your agents can keep running in the background; when you open it again, it reconnects to them.

## Security

Demiurge needs an active Demiurge license to run. It checks the license each time it starts, and the license renews automatically each day you are online. If your license expires, sign in with Google again to renew your Demiurge license. This is not a model account.

Security issues: please do not open a public issue. See [SECURITY.md](SECURITY.md).

## Documentation

| I want to... | Start here |
| --- | --- |
| Install Demiurge and sign in | [Install](https://docs.taiwansi.org/start/install) · [Sign in and your license](https://docs.taiwansi.org/start/sign-in) |
| Start my first project | [Your first project](https://docs.taiwansi.org/start/first-project) |
| Update or uninstall | [Updating and uninstalling](https://docs.taiwansi.org/start/updating) |
| Understand agents and brains | [Agents and roles](https://docs.taiwansi.org/concepts/agents) · [Brains](https://docs.taiwansi.org/concepts/brains) |
| Run flows with Auto-Swarm | [Flows and Auto-Swarm](https://docs.taiwansi.org/concepts/flows) · [pstack for coding projects](https://docs.taiwansi.org/concepts/pstack) |
| Answer questions and approvals | [Needs you](https://docs.taiwansi.org/concepts/needs-you) |
| Set up an agent CLI | [Claude Code](https://docs.taiwansi.org/clis/claude-code) · [Codex](https://docs.taiwansi.org/clis/codex) · [Antigravity](https://docs.taiwansi.org/clis/antigravity) · [Hermes](https://docs.taiwansi.org/clis/hermes) · [pi](https://docs.taiwansi.org/clis/pi) |
| Know what leaves my Mac | [Privacy and license](https://docs.taiwansi.org/help/privacy-and-license) |
| Fix a problem | [FAQ](https://docs.taiwansi.org/help/faq) · [Troubleshooting](https://docs.taiwansi.org/help/troubleshooting) |
| Give feedback or report a security issue | [Feedback and security](https://docs.taiwansi.org/help/feedback) |
| See what changed | [v0.1.19 release notes](https://docs.taiwansi.org/releases/v0.1.19) · [Changelog](CHANGELOG.md) |

## Feedback

Demiurge's source code is not public, so there are no pull requests. Your feedback still shapes it:

* [Report a bug](https://github.com/Wallyliu1111/Demiurge/issues/new?template=bug_report.yml): include your Demiurge version, macOS version and the CLIs you use.
* [Request a feature](https://github.com/Wallyliu1111/Demiurge/issues/new?template=feature_request.yml).
* Discord: [discord.gg/G8gYRp2UxY](https://discord.gg/G8gYRp2UxY)
* Email: [wallyliu0108@gmail.com](mailto:wallyliu0108@gmail.com)

## License

Demiurge is not open source; use is licensed per Google account. Free during early access. Pricing may change later. Model usage is billed by your own Claude, OpenAI or Google subscription. See the [Terms of Use](LICENSE.md).

[pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT License), bundled as a built-in skill. Demiurge is not affiliated with pstack's author or Cursor. Auto-Swarm is Demiurge's own feature, not pstack's `swarm` skill.

Claude Code, Codex, Antigravity, Hermes and pi are the products and trademarks of their owners. Demiurge is not affiliated with Anthropic, OpenAI or Google.
