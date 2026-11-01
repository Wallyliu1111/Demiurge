<p align="center">
  <img src="./assets/readme/hero.png" width="100%" alt="Demiurge：把 claude、codex、agy 組成一個團隊。Leader 排流程，app 用程式推進每一關，你只在需要你的時候出手。">
</p>

<p align="center">
  <a href="https://github.com/Wallyliu1111/Demiurge/releases/latest"><b>下載最新版</b></a>
  ·
  <a href="./CHANGELOG.md">更新紀錄</a>
  ·
  <a href="https://github.com/Wallyliu1111/Demiurge/issues">回報問題</a>
  ·
  <a href="#english">English</a>
</p>

Demiurge 是一個 macOS app，把你電腦上的 coding agent CLI 組成一個團隊。支援三家：Claude Code（`claude`）、OpenAI Codex（`codex`）、Google Antigravity（`agy`）。每位代理有名字、職位、大腦和工作資料夾，會互相交棒；要你決定的事，都集中在同一個地方。

Demiurge 不含任何模型或訂閱：代理用的是你自己安裝、登入的 CLI，費用照各家的方案計算。

<p align="center">
  <img src="./assets/readme/proof.png" width="100%" alt="三張真實畫面：流程圖上一次性關卡掛兩個子代理、側邊列出每個子代理的結論；審批與提問頁依原因分成四組；已封存的專案只看不動">
</p>

## 功能

- **代理團隊**：god（總管）、每個專案一位 Leader、Executor（執行者）和臨時工。每位代理有自己的大腦（CLI＋模型＋思考強度）、工作資料夾和記憶。
- **流程圖**：Leader 送來流程圖，你核准後，app 用程式一關一關推進。每一關可以是常駐的 Executor，也可以是用完就丟的一次性執行。退回線讓沒過的工作回到上一關。
- **子代理與把關者**：一次性的關卡可以掛幾個子代理，各看一個面向（例如安全、效能）。結論交給把關者，程式並固定抽驗一份全文。
- **需要你**：提問、審批、流程暫停、卡住的代理都集中在一頁，依原因分成四組；同一張卡只通知一次。手機推播（ntfy）可以選擇打開。
- **看得到在做什麼**：每位代理有自己的終端機，或原生模式的對話頁；另外有成果與報告頁，帳本記下每次執行的費用。
- **封存與還原**：流程和專案都能封存；封存的代理不會再被叫醒，需要時再還原。

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="一輪流程怎麼跑：你說要做什麼、Leader 送流程圖、你核准、程式推進每一關（常駐或一次性，子代理加把關者）、成果與報告">
</p>

## 系統需求

- Apple 晶片（M 系列）的 Mac。
- 至少一家 CLI 已經安裝並登入：
  - [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（`claude`）
  - [Codex CLI](https://github.com/openai/codex)（`codex`）
  - [Antigravity](https://antigravity.google)（`agy`）
- 介面目前只有繁體中文。

## 安裝

1. 到 [Releases](https://github.com/Wallyliu1111/Demiurge/releases/latest) 下載 `Demiurge-<版本>-mac-arm64.dmg`。想核對檔案的話，同一頁有 `.sha256`。
2. 打開 dmg，把 Demiurge 拖進旁邊的「應用程式」資料夾，再退出 dmg。
3. 第一次打開：Demiurge 還沒經過 Apple 公證，macOS 會說「無法驗證是否包含惡意軟體」。
   1. 在跳出的視窗按「完成」（不要丟到垃圾桶）。
   2. 打開「系統設定」→「隱私權與安全性」，往下捲，在「已阻擋 Demiurge」旁邊按「強制打開」。
   3. 輸入 Mac 的密碼，再按一次「打開」。之後就能正常打開。

v0.1.0 的安裝檔是 zip：解壓縮後把 `Demiurge.app` 拖進「應用程式」，其他步驟一樣。

也可以在終端機移除下載標記，就不會被擋：

```bash
xattr -dr com.apple.quarantine /Applications/Demiurge.app
```

核對下載的檔案（跟 `.sha256` 裡的值比）：

```bash
shasum -a 256 ~/Downloads/Demiurge-*-mac-arm64.dmg
```

## 更新與移除

- **更新**：下載新版，取代「應用程式」裡的 `Demiurge.app`。你的代理和資料不會動。
- **資料放在哪**：
  - app 的資料庫和設定在 `~/Library/Application Support/Demiurge/`。
  - 代理的身分、技能和 clone 下來的專案在 `~/Demiurge/`。
- **移除**：把 `Demiurge.app` 丟到垃圾桶。要連資料一起刪，再刪上面兩個資料夾。裡面有你所有代理的紀錄，刪了救不回來。

## 隱私

- Demiurge 不收集、也不回傳任何使用資料，資料都存在你的 Mac 上。
- 代理工作時，提示和需要的檔案內容會由各家 CLI 送到它們的服務（Anthropic、OpenAI、Google），照各家的條款處理。
- 手機推播預設是關的。打開後，通知會經過你設定的 ntfy 伺服器。
- 代理做出來的網頁成果，在 app 裡預覽時可能會從公開的 CDN（例如 cdnjs、unpkg、jsdelivr）載入函式庫。

## 已知限制

- 早期版本（0.x），功能和畫面還會改。
- 還沒經過 Apple 公證，只有 Apple 晶片的版本。
- 只在開發者自己的 Mac 上測過。真的 CLI 的行為會隨各家更新而變。
- 各版的變更與注意事項，見 [CHANGELOG.md](./CHANGELOG.md)。

## 回報問題

到 [Issues](https://github.com/Wallyliu1111/Demiurge/issues) 開一張單，選「問題回報」或「功能建議」，填上版本、macOS 版本和用的 CLI。安全問題請不要公開回報，做法見 [SECURITY.md](./SECURITY.md)。

## 授權

Demiurge 可以免費下載、使用，作者保留所有權利。不提供原始碼，不得重新散布或反向工程。完整條款見 [LICENSE.md](./LICENSE.md)。

---

## English

**Demiurge** is a macOS app that turns the coding-agent CLIs on your Mac — Claude Code (`claude`), OpenAI Codex (`codex`) and Google Antigravity (`agy`) — into a team. A Leader proposes a workflow, you approve it, and the app moves the work from stage to stage; you step in only when something needs you. It ships no model or subscription: the agents use the CLIs you installed and signed in to.

- **Requires** an Apple-silicon Mac and at least one of the three CLIs, installed and signed in. The interface is in Traditional Chinese.
- **Install**: download `Demiurge-<version>-mac-arm64.dmg` from [Releases](https://github.com/Wallyliu1111/Demiurge/releases/latest) and drag Demiurge onto Applications. The app is not notarized yet: the first time, open it from System Settings → Privacy & Security → Open Anyway.
- **Privacy**: Demiurge collects no usage data. Prompts go from each CLI to its own provider.
- **License**: free to use; all rights reserved; no source code is published. See [LICENSE.md](./LICENSE.md).
