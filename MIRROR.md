# DSH-Ai · Kelivo 镜像

本仓库是 [Chevey339/kelivo](https://github.com/Chevey339/kelivo) 的完整源码镜像，保留一份可自行编译、可追溯上游历史的副本。

- **上游**：<https://github.com/Chevey339/kelivo>（默认分支 `master`）
- **同步**：`.github/workflows/sync-upstream.yml`，每 3 天检查一次；上游有任何变化时强制镜像全部分支与标签
- **与上游的差异**：`master` = 上游 `master` + 本文件 + 同步工作流。每次同步都会以一个新的提交重新叠加，因此始终只比上游多一个提交；其余分支与上游同名同内容
- **构建**：在 Actions 里手动运行 `Flutter Multi-Platform Build Stable 3.47`（与上游发布链路一致：Flutter 3.47.6，Android / iOS / macOS / Windows / Linux）
- **产物**：默认上传为 Actions artifact；需要长期保存时把 `publish_release` 设为 true 并填写标签

## 许可

上游为 **GNU Affero General Public License v3.0**。本镜像同样受 AGPL-3.0 约束：

- 分发本仓库的编译产物时，必须同时提供对应源码；
- 修改后的版本继续以 AGPL-3.0 授权，不得附加额外限制；
- 上游版权归 Chevey339 及其贡献者所有。

## 说明

- 本仓库与上游作者无隶属关系，仅是个人镜像。
- iOS 产物为**未签名** IPA；macOS 产物未签名/未公证，除非自行配置证书相关 secrets。
- 仓库内的 `ios/sandbox/`、`android/app/src/main/jniLibs/` 等第三方组件仍受各自许可证约束，详见各自的 `NOTICE`。

<!--SYNC_STATUS-->
最后同步：2026-12-04 13:43 UTC · 上游 `aedffe7` · 上游分支 23 个
