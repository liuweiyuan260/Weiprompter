# Weiprompter 1.3.0

Weiprompter 1.3.0 — 本地离线语音跟随：念到哪，当前句高亮到哪。

## 下载

- `Weiprompter-1.3.0.apk`（最新正式签名版，arm64-v8a，Android 7.0+）
- 旧版本保留：
  - [v1.1.2-SP2](https://github.com/weiwei227/Weipormpter/releases/tag/v1.1.2-SP2)
  - [v1.1.2](https://github.com/weiwei227/Weipormpter/releases/tag/v1.1.2)
  - [v1.1.1](https://github.com/weiwei227/Weipormpter/releases/tag/v1.1.1)
  - [v1.1.0](https://github.com/weiwei227/Weipormpter/releases/tag/v1.1.0)
  - [v1.0.2](https://github.com/weiwei227/Weipormpter/releases/tag/v1.0.2)
  - [v1.0.1](https://github.com/weiwei227/Weipormpter/releases/tag/v1.0.1)
  - [v1.0.0](https://github.com/weiwei227/Weipormpter/releases/tag/v1.0.0)

## 本次更新

- 应用品牌更名为 **Weiprompter**；GitHub 仓库更名为 **Weipormpter**。应用包名保持 `com.cueflow.app`，可覆盖安装并保留已有脚本和设置。
- 【逐句跟】升级为本地语音跟随：显示完整脚本，当前句高亮，已读句变暗，后文稍暗但清晰。
- 内置 sherpa-onnx 小型中文流式模型，压缩约 20 MB，完全离线，不联网、不上传音频。
- 通过字符/词级对齐处理停顿、临时插话、说错重念和跳句；识别不到内容时保持当前句。
- 当前句自动滚动到阅读位置；保留手动上一句/下一句作为兜底。
- 拍照识别继续使用系统相机；PDF 直接读取文字层；保留全部旧功能。
- Release 只打包 arm64-v8a，控制内置语音模型的 APK 体积。

## 校验

- 大小：72,960,381 字节
- SHA-256：

`60020173398BFC91CC2863C54E24880F806BA25630FCC3D697D405D1E9B26FE9`

## 测试

- 39 个 JVM 单元测试
- 11 个设备端测试（含中文流式 ASR 实际 wav 识别）
- lint：0 errors / 0 warnings

## 说明

- 内置模型为中文；英文脚本建议使用手动切句。
- 完全离线，无 `INTERNET` 权限。
- APK 使用项目测试签名证书；发布到应用商店前请用自己的密钥重新签名。
