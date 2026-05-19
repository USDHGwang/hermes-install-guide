# Hermes Agent 安裝指南

**Windows WSL2 / macOS 完整安裝指南 · 適合新手的完整流程**

---

## 📋 開始之前

這份指南會帶你安裝 Hermes Agent，並接上 NVIDIA NIM 作為 AI 後端。

**支援平台：**
- Windows 10 / 11（透過 WSL2）
- macOS（Intel / Apple Silicon）

**你需要準備：**
- NVIDIA NIM API Key（免費申請）
- Telegram 或 Discord 帳號（選用）
- 基本終端機操作能力（複製貼上即可）

---

## 🪟 Windows WSL2 安裝流程

### Step 0　啟用 WSL2

以系統管理員身份開啟 PowerShell：

```powershell
wsl --install
```

安裝完成後重新開機，重開後會自動初始化 Ubuntu。

### Step 1　確認 WSL2 版本

```powershell
wsl --list --verbose
```

應該看到：

```
Ubuntu-22.04    Running    2
```

> VERSION 必須是 2。

### Step 2　進入 Ubuntu

```bash
wsl -d Ubuntu-22.04
```

之後所有指令都在 Linux 終端裡執行。

### Step 3　安裝 Python 3.11

Ubuntu 22.04 預設是 Python 3.10，Hermes 需要 Python 3.11+。

```bash
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install python3.11 python3.11-venv python3.11-dev -y
```

確認版本：

```bash
python3.11 --version
```

### Step 4　安裝 Node.js

Hermes 安裝腳本會依賴 Node.js/npm。Ubuntu apt 預設版本太舊，請用 NodeSource：

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

確認：

```bash
node -v
npm -v
```

### Step 5　安裝 Hermes Agent

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

> ⚠️ 安裝位置可能依系統與權限不同而變化。

安裝完成後：

```bash
source ~/.bashrc
```

確認：

```bash
hermes --version
```

看到版本號即可，不一定是 v0.13.0：

```
Hermes Agent vX.X.X
```

---

## 🍎 macOS 安裝流程

**支援版本：** macOS Ventura / Sonoma / Sequoia · Intel Mac / Apple Silicon（M1 / M2 / M3 / M4）

> ⚠️ 建議使用 Apple Silicon + Homebrew。

### Step 0　安裝 Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

安裝完成後：

**Apple Silicon：**
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**Intel Mac：**
```bash
echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/usr/local/bin/brew shellenv)"
```

確認：

```bash
brew --version
```

### Step 1　安裝 Python 3.11 與 Node.js

```bash
brew install python@3.11 node
```

### Step 2　設定 Python PATH

**Apple Silicon：**
```bash
echo 'export PATH="/opt/homebrew/opt/python@3.11/bin:$PATH"' >> ~/.zshrc
```

**Intel Mac：**
```bash
echo 'export PATH="/usr/local/opt/python@3.11/bin:$PATH"' >> ~/.zshrc
```

重新載入並加上 alias：

```bash
source ~/.zshrc
echo 'alias python=python3.11' >> ~/.zshrc
echo 'alias pip=pip3.11' >> ~/.zshrc
source ~/.zshrc
```

確認：

```bash
python3.11 --version
node -v
npm -v
```

### Step 3　安裝 Hermes Agent

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

安裝完成後：

```bash
source ~/.zshrc
```

確認：

```bash
hermes --version
```

看到版本號即可，不一定是 v0.13.0：

```
Hermes Agent vX.X.X
```

---

## ⚙️ 設定 NVIDIA NIM

```bash
hermes setup
```

依序填入：

1. **Provider** → 選 `8. NVIDIA NIM`
2. **Base URL** → 直接 Enter（預設 `https://integrate.api.nvidia.com/v1`）
3. **API Key** → 輸入你的 `nvapi-xxxx`
4. **Model** → 推薦 `deepseek-ai/deepseek-v4-flash`
5. **Messaging Gateway** → 先選 `Skip`，之後可再設定

> ⚠️ **NVIDIA NIM 免費方案限制：** 40 RPM（每分鐘 40 次請求），無到期限制，日常使用足夠。大型長任務建議之後改用 OpenRouter。

---

## 🚀 啟動 TUI

```bash
hermes --tui
```

成功畫面：

```
⚕ NOUS HERMES - AI Agent Framework
Hermes Agent vX.X.X · provider: nvidia
❯
```

直接輸入即可與 Hermes 對話，支援中文。

---

## 📱（選用）接 Telegram / Discord

### Telegram Bot 設定

1. Telegram 搜尋 `@BotFather`
2. 發送 `/newbot` 並建立 Bot
3. BotFather 會給你 token：`7123456789:AAHxxxxxxxxxxxxxxxxxxxx`

### Discord Bot 設定

1. 開啟 [Discord Developer Portal](https://discord.com/developers/applications)
2. 建立 Application
3. 左側 Bot → Reset Token
4. 開啟 **Message Content Intent**
5. OAuth2 → Scopes 勾選 `bot`
6. Bot Permissions 勾選 **Send Messages + Read Message History**
7. 使用授權 URL 邀請 bot

### 設定 Gateway

```bash
hermes setup gateway
```

填入 Bot Token 與 User ID。

### 啟動 Gateway

開兩個終端：

```bash
# 視窗一
hermes gateway run

# 視窗二
hermes --tui
```

---

## ⚙️ 常用指令

| 指令 | 功能 |
|------|------|
| `hermes --tui` | 進入 TUI |
| `hermes model` | 切換 model/provider |
| `hermes setup` | 重新設定 |
| `hermes gateway run` | 啟動 Gateway |
| `hermes gateway status` | 查看 Gateway 狀態 |
| `hermes update` | 更新 Hermes |
| `hermes config edit` | 編輯設定 |
| `/help` | 查看指令（在 TUI 內輸入） |

---

## 🔧 常見問題

### HTTP 410

代表 model 已下架。查看目前可用模型：

```bash
curl -s https://integrate.api.nvidia.com/v1/models \
  -H "Authorization: Bearer $NVIDIA_API_KEY" \
  | python3 -m json.tool | grep '"id"'
```

重新切換：

```bash
hermes model
```

### Improper token

Discord Token 錯誤。重新前往 [Discord Developer Portal](https://discord.com/developers/applications)，Reset Token 後重新設定。

### 找不到 python3.11

```bash
which python3.11
source ~/.zshrc
```

### Apple Silicon Node 模組問題

部分 native module 需要 Rosetta：

```bash
softwareupdate --install-rosetta
```

### Homebrew 指令不存在

**Apple Silicon：**
```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**Intel：**
```bash
eval "$(/usr/local/bin/brew shellenv)"
```

---

## 🔗 官方資源

- [Nous Research Hermes Agent GitHub](https://github.com/NousResearch/hermes-agent)
- [NVIDIA NIM](https://build.nvidia.com/)
- [Discord Developer Portal](https://discord.com/developers/applications)
- [Telegram BotFather](https://t.me/BotFather)

---

*有問題歡迎開 Issue 或 PR。*
