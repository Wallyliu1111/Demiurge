# Demiurge — 不同的 AI，同一個專案，同一個團隊。

pstack 自動化的最佳實踐。

[English](README.md) · **繁體中文**

<p align="center">
  <picture>
    <img src="images/screenshot.png" alt="Demiurge 總覽：六個代理用五種 CLI：Claude Code、Codex、Antigravity、Hermes 和 pi">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Wallyliu1111/Demiurge/releases/latest"><img src="https://img.shields.io/github/v/release/Wallyliu1111/Demiurge?style=flat-square&label=release" alt="最新版本"></a>
  <a href="https://docs.taiwansi.org/zh-TW/start/install"><img src="https://img.shields.io/badge/macOS-Apple%20silicon-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS（Apple 晶片）"></a>
  <a href="https://discord.gg/G8gYRp2UxY"><img src="https://img.shields.io/badge/discord-join-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-Terms%20of%20Use-lightgrey?style=flat-square" alt="授權：使用條款"></a>
</p>

Demiurge 是 Mac 上的 app，把你 Mac 上的程式代理 CLI 組成一個團隊。你說專案要做什麼；專案代理把工作排成流程；app 把工作一關一關往下推。只有需要你的時候，才會找你。Demiurge 目前是 early access：功能和畫面還會隨版本調整。見[更新紀錄](CHANGELOG.md)。

**你的模型，你的帳號。** Demiurge 不是模型服務。Claude Code、Codex、Antigravity 等 CLI 照舊用你自己的帳號登入，模型費用由你自己的訂閱支付。代理做的事都留在你的 Mac 上。Demiurge 不收你的對話、專案名稱、檔案名稱或檔案內容，也不收模型帳號或金鑰。代理工作時，各家 CLI 會照各自服務商的條款，把提示詞和需要的檔案內容送到它自己的服務商。

**登入與使用資料。** 第一次打開 Demiurge 時，用 Google 帳號登入，啟用免費的 early access 授權。這不是模型帳號。為了讓你的 Demiurge 授權保持有效，Demiurge 會記下你的 Google 帳號編號和 email、一個隨機的安裝編號、哪幾天有打開 app，以及 app 的版本，用來計算有多少人在用 Demiurge。授權伺服器不存你的 IP 位址。如果你讓「與開發者分享使用資料」保持打開（預設打開），Demiurge 還會送出這些次數：每天開了多久、啟動了幾個代理、各家 CLI 用了幾次、打開了哪些頁面。可以隨時在「設定 → 授權與隱私」關掉。手機推播預設關閉。保存哪些資料、留多久、怎麼要求刪除：見[隱私權政策](https://taiwansi.org/demiurge/privacy)。

[網站](https://taiwansi.org/demiurge/) · [文件](https://docs.taiwansi.org/zh-TW/) · [開始使用](https://docs.taiwansi.org/zh-TW/start/install) · [常見問題](https://docs.taiwansi.org/zh-TW/help/faq) · [Discord](https://discord.gg/G8gYRp2UxY)

## 示範影片

https://github.com/user-attachments/assets/1f3c1a07-3e09-4821-8182-fdc38df61af8

## 安裝

需要：

* 一台 Apple 晶片（M1 以後）的 Mac，macOS 12 Monterey 以後。
* 一個 Google 帳號，用來啟用免費的 Demiurge early access 授權。
* 至少一個下面的代理 CLI，已經安裝，並用你自己的帳號登入。模型費用由你在各家服務商的方案支付；Demiurge 不經手你的模型帳號或金鑰。
  * [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（`claude`）
  * [Codex CLI](https://github.com/openai/codex)（`codex`）
  * [Antigravity](https://antigravity.google)（`agy`）
  * [Hermes](https://github.com/NousResearch/hermes-agent)（`hermes`）
  * [pi](https://github.com/earendil-works/pi/tree/main/packages/coding-agent)（`pi`）

接著：

1. 從 [Releases](https://github.com/Wallyliu1111/Demiurge/releases/latest) 下載 `Demiurge-<版本>-mac-arm64.dmg`。同一頁有 `.sha256` 檔，可以核對下載的檔案：
   ```sh
   shasum -a 256 ~/Downloads/Demiurge-*-mac-arm64.dmg
   ```
2. 打開磁碟映像檔，把 Demiurge 拖到「應用程式」。

介面跟著 Mac 的語言（英文或繁體中文）。可以在「設定」裡改，Demiurge 重新啟動後生效。

更多：[安裝](https://docs.taiwansi.org/zh-TW/start/install) · [更新與移除](https://docs.taiwansi.org/zh-TW/start/updating)

## 快速開始

1. 第一次打開 Demiurge 時，按「用 Google 登入」啟用免費的 early access 授權，再到瀏覽器完成登入。接著 Demiurge 會問要不要「與開發者分享使用資料」（見[隱私與授權](https://docs.taiwansi.org/zh-TW/help/privacy-and-license)），按「繼續」。
2. 還沒登入代理 CLI 的話，用你自己的帳號登入。
3. 開一個新對話（⌘N）。在「今天要做什麼？」底下說說專案要做什麼，再用「選資料夾」挑專案的資料夾。
4. 專案代理會提出流程：每一關由誰做、用哪個大腦、誰把工作交給誰。看過流程圖，再核准。

   ![核准流程：左邊是流程圖，右邊是核准卡](images/usage-approve-flow.png)

5. app 照流程指定的代理和大腦執行每一關。這張圖裡，UI（Claude Code）已經做完，Test（Antigravity）和 Review（Codex）同時跑完，Deploy（pi）正在跑。

   ![執行中的流程：UI、Test、Review 做完，Deploy 正在跑](images/usage-flow-running.png)

6. 代理有問題要問、或需要你核准時，會出現在「需要你」。用 1～9 鍵選答案。

   ![需要你：代理問深色模式要用哪個主色](images/usage-needs-you.png)

一步一步來：[登入與授權](https://docs.taiwansi.org/zh-TW/start/sign-in) · [你的第一個專案](https://docs.taiwansi.org/zh-TW/start/first-project)

## 運作方式

* **一個團隊，多種 AI。** 一個主代理、每個專案一個專案代理，再加上執行代理。每個代理有自己的大腦（CLI、模型和思考強度）、自己的工作資料夾和自己的記憶。支援 Claude Code、Codex、Antigravity、Hermes 和 pi。見[代理與角色](https://docs.taiwansi.org/zh-TW/concepts/agents)和[大腦](https://docs.taiwansi.org/zh-TW/concepts/brains)。
* **Auto-Swarm。** 專案代理把工作拆成流程，每一關委派給一個代理，各用自己的 CLI、模型和思考強度。你核准流程後，app 執行每一關；互不相依的關卡會同時跑。見[流程與 Auto-Swarm](https://docs.taiwansi.org/zh-TW/concepts/flows)。
* **pstack 自動化。** 要交出程式的專案，專案代理照 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 的 playbook（功能、修 bug、重構、效能）排流程，程式上線前由另一家的 CLI 審查。見[開發類專案的 pstack](https://docs.taiwansi.org/zh-TW/concepts/pstack)。
* **需要你。** 提問、核准、等你決定的流程和卡住的代理，都集中在一個地方，依原因分組。每張卡只通知你一次。見[需要你](https://docs.taiwansi.org/zh-TW/concepts/needs-you)。
* **看得到每個代理在做什麼。** 每個代理都有自己的終端機或對話頁。
* **持續工作。** 關掉 Demiurge 後，代理可以在背景繼續跑；再打開時會重新接上。

## 安全性

Demiurge 要有有效的 Demiurge 授權才能使用。每次啟動時會檢查授權，每天連上網路時授權會自動續期。授權過期的話，重新用 Google 登入，就會續期你的 Demiurge 授權。這不是模型帳號。

資安問題：請不要開公開的 issue，見 [SECURITY.md](SECURITY.md)。

## 文件

| 我想要… | 從這裡開始 |
| --- | --- |
| 安裝 Demiurge 並登入 | [安裝](https://docs.taiwansi.org/zh-TW/start/install) · [登入與授權](https://docs.taiwansi.org/zh-TW/start/sign-in) |
| 開始第一個專案 | [你的第一個專案](https://docs.taiwansi.org/zh-TW/start/first-project) |
| 更新或移除 | [更新與移除](https://docs.taiwansi.org/zh-TW/start/updating) |
| 了解代理和大腦 | [代理與角色](https://docs.taiwansi.org/zh-TW/concepts/agents) · [大腦](https://docs.taiwansi.org/zh-TW/concepts/brains) |
| 用 Auto-Swarm 跑流程 | [流程與 Auto-Swarm](https://docs.taiwansi.org/zh-TW/concepts/flows) · [開發類專案的 pstack](https://docs.taiwansi.org/zh-TW/concepts/pstack) |
| 回答提問、處理核准 | [需要你](https://docs.taiwansi.org/zh-TW/concepts/needs-you) |
| 設定代理 CLI | [Claude Code](https://docs.taiwansi.org/zh-TW/clis/claude-code) · [Codex](https://docs.taiwansi.org/zh-TW/clis/codex) · [Antigravity](https://docs.taiwansi.org/zh-TW/clis/antigravity) · [Hermes](https://docs.taiwansi.org/zh-TW/clis/hermes) · [pi](https://docs.taiwansi.org/zh-TW/clis/pi) |
| 知道哪些資料會離開我的 Mac | [隱私與授權](https://docs.taiwansi.org/zh-TW/help/privacy-and-license) |
| 解決問題 | [常見問題](https://docs.taiwansi.org/zh-TW/help/faq) · [疑難排解](https://docs.taiwansi.org/zh-TW/help/troubleshooting) |
| 給意見或回報資安問題 | [意見回饋與資安](https://docs.taiwansi.org/zh-TW/help/feedback) |
| 看改了什麼 | [v0.1.19 版本說明](https://docs.taiwansi.org/zh-TW/releases/v0.1.19) · [更新紀錄](CHANGELOG.md) |

## 意見回饋

Demiurge 的原始碼沒有公開，所以不收 pull request。你的意見還是會影響它：

* [回報 bug](https://github.com/Wallyliu1111/Demiurge/issues/new?template=bug_report.yml)：請寫上 Demiurge 版本、macOS 版本和你用的 CLI。
* [提出功能需求](https://github.com/Wallyliu1111/Demiurge/issues/new?template=feature_request.yml)。
* Discord：[discord.gg/G8gYRp2UxY](https://discord.gg/G8gYRp2UxY)
* Email：[wallyliu0108@gmail.com](mailto:wallyliu0108@gmail.com)

## 授權

Demiurge 不是開源軟體；使用授權以 Google 帳號為單位。Early access 期間免費，之後的價格可能改變。模型費用由你自己的 Claude、OpenAI 或 Google 訂閱支付。見[使用條款](LICENSE.md)。

[pstack](https://github.com/cursor/plugins/tree/main/pstack) 由 Lauren Tan 製作（MIT 授權），內建為技能。Demiurge 和 pstack 的作者、Cursor 沒有隸屬關係。Auto-Swarm 是 Demiurge 自己的功能，不是 pstack 的 `swarm` 技能。

Claude Code、Codex、Antigravity、Hermes 和 pi 是各自擁有者的產品和商標。Demiurge 和 Anthropic、OpenAI、Google 沒有隸屬關係。
