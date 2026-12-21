# Pilot 采题（Chrome 扩展构建产物）

本仓库仅存放 **Pilot 采题** Chrome 扩展的构建产物，由主仓库 `mittywave/MathPilot`（`main` 分支）在日常构建和 `3001` 自动切版时自动同步。

- 扩展源码位于 `mittywave/MathPilot` 的 `extensions/mathpilot-capture/`。
- 请勿直接修改本仓库内的构建文件（下次同步会被覆盖）；`README.md` 会被保留。

## 安装

1. 拉取仓库：
   ```bash
   git clone git@github.com:mittywave/pilot-capture.git
   ```
2. 打开 `chrome://extensions`，开启右上角「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择本仓库目录。

## 更新

1. 在本仓库目录执行 `git pull`。
2. 在 `chrome://extensions` 中点击「Pilot 采题」卡片上的刷新按钮。

## 默认目标地址

当前构建默认包含 `http://localhost:3001`、`http://127.0.0.1:3001` 和 `http://mittydemacbook-pro.local:3001`（详见 `build-targets.json`），也可以在插件弹窗里填写局域网内其他 Pilot 的 `http://` 地址。
