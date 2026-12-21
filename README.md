# Pilot 采题（Chrome 扩展构建产物）

本仓库仅存放 **Pilot 采题** Chrome 扩展的构建产物，由主仓库 `mittywave/MathPilot`（`main` 分支）在日常构建和 `3001` 自动切版时自动同步。

- 扩展源码位于 `mittywave/MathPilot` 的 `extensions/mathpilot-capture/`。
- 请勿直接修改本仓库内的构建文件（下次同步会被覆盖）；`README.md` 会被保留。

## 安装

方式一（直接下载 ZIP，无需安装 Git）：
- 下载 [main.zip](https://github.com/mittywave/pilot-capture/archive/refs/heads/main.zip) 并解压。

方式二（使用 Git，方便后续更新）：
```bash
git clone https://github.com/mittywave/pilot-capture.git
```

然后在 Chrome 打开 `chrome://extensions`：
1. 开启右上角「开发者模式」。
2. 点击「加载已解压的扩展程序」，选择解压后或克隆的文件夹。

## 更新

- 使用 Git：在目录中执行 `git pull`，然后在 `chrome://extensions` 点击「Pilot 采题」卡片上的刷新按钮。
- 使用 ZIP：重新下载 `main.zip` 覆盖解压到同一目录，然后在 `chrome://extensions` 点击刷新按钮。

## 默认目标地址

当前构建默认包含 `http://localhost:3001`、`http://127.0.0.1:3001` 和 `http://mittydemacbook-pro.local:3001`（详见 `build-targets.json`），也可以在插件弹窗里填写局域网内其他 Pilot 的 `http://` 地址。
