# WDA 云端编译

这个仓库只有一件事：用 GitHub Actions 的免费 macOS 云机，
把 [appium/WebDriverAgent](https://github.com/appium/WebDriverAgent) 编译成
**未签名的 WebDriverAgentRunner.ipa**。

## 用法

Actions 页面 → Build WDA ipa → Run workflow → 跑完后在该次运行页面底部
Artifacts 下载 `WebDriverAgentRunner-ipa`。

未签名 ipa 由 Sideloadly 在 Windows 上用个人 Apple ID 现签现装。
