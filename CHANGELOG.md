# Changelog · 更新紀錄

Installers for each version are on [Releases](https://github.com/Wallyliu1111/Demiurge/releases). Entries before v0.1.18 are in Traditional Chinese.

每一版的安裝檔在 [Releases](https://github.com/Wallyliu1111/Demiurge/releases)。

## v0.1.19

### What's changed
- **New agents no longer stall at Claude Code's folder-trust question.** In a folder inside a git repository, Claude Code 2.1.340 asks whether to trust the folder and its whole repository. Demiurge now reads this question and answers Yes only when it would also answer for the repository's folder; otherwise it notifies you at the top right and presses nothing. It also reads the question when its key hints are in lower case, as Claude Code 2.1.341's changelog describes.
- The installer is `Demiurge-0.1.19-mac-arm64.dmg`, with a `.sha256` file to check the download.

## v0.1.18

The first release on GitHub since v0.1.0. v0.1.16 was published briefly and withdrawn; this version replaces it.

### What's new
- **English interface.** Demiurge follows your Mac's language (English or Traditional Chinese). You can change it in Settings; the new language takes effect after Demiurge restarts.
- **Sign in with Google for your Demiurge license.** The first time Demiurge opens, click **Sign in with Google** and finish signing in in your browser. This activates your free Demiurge early-access license. The license is for Demiurge only: model usage is still billed by your own plan with each provider.
- **Share usage data with the developer.** After you sign in, Demiurge asks whether to share usage counts. It is on by default; you can turn it off any time in **Settings → License & privacy**.
- **Stronger license protection.** Without a license, Demiurge does not start agents or do any work for them. After you sign in, the same window is ready to use, with no restart.
- **Notarized by Apple.** The first launch needs no Open Anyway step.
- **Esc no longer leaves Claude Code agents busy.** After you press Esc to stop a Claude Code turn, or to leave one of its menus, the agent no longer stays marked as busy. Demiurge checks the screen 2 seconds later and, once the turn has stopped, marks the agent idle.
- **Claude Code's auto mode screens no longer stall agents.** When Claude Code 2.1.340 shows one of its two auto mode setup screens, Demiurge closes it for Execution Agents. For the Main Agent and Project Agents, it notifies you at the top right instead.
- **Automatic retries after Claude API errors.** When Claude Code stops on an API error, Demiurge retries after 30 seconds, 2 minutes and 5 minutes. It notifies you only if all three retries fail.
- **Flows grouped in the sidebar.** When a project has two or more flows, the sidebar and the org chart group Execution Agents by flow, each under a header you can collapse.
- The installer is `Demiurge-0.1.18-mac-arm64.dmg`, with a `.sha256` file to check the download.

### Good to know
- When Demiurge starts, and every 6 hours, it compares the model lists of Codex and Antigravity with the ones it knows. If they differ, the Main Agent looks the models up again, using your own CLI quota.
- Until you sign in, terminal agents still running in the background from an earlier session keep running, but Demiurge does nothing for them.
- Apple silicon only.

## v0.1.1

安裝檔改成 dmg。

### 變更
- 安裝檔從 zip 改成 dmg：打開 dmg，把 Demiurge 拖進旁邊的「應用程式」資料夾就裝好。
- app 本身和 v0.1.0 相同。

### 注意
- 還沒經過 Apple 公證，第一次打開時 macOS 會說「無法驗證是否包含惡意軟體」。到「系統設定」→「隱私權與安全性」，按 Demiurge 旁邊的「強制打開」就能用，詳見 [README](./README.md#安裝)。
- 只有 Apple 晶片的版本；介面只有繁體中文。

## v0.1.0

第一個公開版本。

### 代理團隊
- 在 app 裡開 Claude Code、Codex、Antigravity 三家 CLI 的代理；每位代理有身分（god、Leader、Executor、臨時工）、大腦（CLI＋模型＋思考強度）、工作資料夾和記憶。
- 代理之間互寄信件、派任務、提問、申請審批、發布成果；代理用 `wb` 指令和 app 說話。
- 新增代理時可以從 GitHub clone 專案；每個帳號一個資料夾；每次啟動都要指定模型。

### 流程
- Leader 送來流程圖，你核准後，app 用程式一關一關推進；退回線、等你審的關卡、帶缺口接受。
- 一次性執行（claude、codex、agy）：每一關用全新的對話做完就結束；帳本記下每次執行的費用。
- 子代理格子：一次性的關卡可以掛最多 6 個子代理（超過 3 個會提醒），各看一個面向；把關者讀它們的結論，程式固定抽驗一份全文。
- 一個專案可以有多條流程；流程圖優先顯示，每個節點寫「做什麼」和「交出什麼」。

### 畫面
- 「需要你」：提問、審批、流程暫停、卡住的代理依原因分成四組，一張卡只通知一次；手機推播（ntfy）可以選擇打開。
- 原生模式的 Executor 有自己的對話頁；一次性的關卡可以看交接包、結果和帳本。
- 流程和專案可以封存、還原、永久刪除；封存的代理不會再被叫醒。刪除流程時，它最後一輪的回報會留在「成果與報告」。

### 注意
- 只有 Apple 晶片的版本，還沒經過 Apple 公證。第一次打開的方法見 [README](./README.md#安裝)。安裝檔是 zip。
- 介面只有繁體中文。
