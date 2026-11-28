<p align="center">
  <img src="https://raw.githubusercontent.com/li1023qwq/WanCode/main/assets/screenshots/welcome.png" alt="WanCode" width="640">
</p>

# WanCode Wiki

WanCode 是面向 Windows 的桌面端 AI 编程工作台：Vue 3 构建界面，Electron 承载窗口，本地运行 OpenCode CLI 并通过 HTTP + SSE 驱动会话与工具调用。

> 这是第三方独立项目，不是 OpenCode 官方客户端。当前为预览版。

## 从哪里开始

| 目标 | 去哪里 |
| --- | --- |
| 下载安装包 | [Releases](https://github.com/li1023qwq/WanCode/releases) |
| 了解功能与本地开发 | [README](https://github.com/li1023qwq/WanCode#readme) |
| 提问与交流 | [Discussions](https://github.com/li1023qwq/WanCode/discussions) |
| 报告缺陷 | [新建 Issue](https://github.com/li1023qwq/WanCode/issues/new/choose) |
| 报告安全问题 | [Security 政策](https://github.com/li1023qwq/WanCode/security/policy) |

## 安装与首次配置

1. 从 Releases 下载对应附件：安装版 `WanCode-<版本>-setup.exe`，或免安装的 `WanCode-<版本>-portable.exe`。
2. 发行包尚未代码签名，Windows SmartScreen 可能提示风险；请确认下载来源为官方 Releases 后再继续。
3. 首次启动后在设置中选择模型提供商，并填写你自己的 API 凭据或本地模型地址。
4. 打开或新建一个工作区目录，即可在会话中输入任务。

> 不要把 GitHub 自动生成的源码压缩包（Source code）当作安装包，那只是仓库源码。

## 常见问题

**安装包在哪里？**
在 Releases 页面。仓库首页右侧的 Packages 是包注册表，本项目没有发布 npm 包，桌面安装包走 Releases。

**为什么没有签名？**
项目处于预览阶段，暂未购买代码签名证书。SmartScreen 提示不代表文件被篡改，但仍请核对 SHA256。

**需要自己编译吗？**
不需要。每一次版本发布都由 GitHub Actions 在 Windows 运行器上构建并自动上传安装包与便携版。

**支持哪些平台？**
当前仅提供 Windows x64 构建，要求 Windows 10/11。

**如何自行构建？**
参见 README 的「本地开发」与「检查与打包」两节，需要 Node.js 24、npm，以及匹配版本的 OpenCode CLI Windows x64。

## 参与贡献

提交前请阅读 [贡献指南](https://github.com/li1023qwq/WanCode/blob/main/CONTRIBUTING.md) 与 [行为准则](https://github.com/li1023qwq/WanCode/blob/main/CODE_OF_CONDUCT.md)。功能想法优先在 Discussions 讨论，缺陷请使用 Issue 模板。

## 许可

WanCode 采用自定义专有许可：源码可查看与评估，未经作者书面许可不得使用、复制、修改或再分发。详见 [LICENSE](https://github.com/li1023qwq/WanCode/blob/main/LICENSE)。这不是开源许可证。
