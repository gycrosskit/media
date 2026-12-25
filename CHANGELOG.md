# 更新日志

## 1.1.2

- HarmonyOS HAR 候选（未发布）。最低兼容版本调整为 HarmonyOS 5.0.2（API 14），目标版本保持 API 22。

## 1.1.0

- 新增三端原始文件／媒体选择，交付 URI/URL、元数据与资源释放合同；旧图像选择 API 保留数量及 32 MiB 聚合预算。
- Maven、Swift Package `GycMedia`（`native-1.1.0`）与私有 OHPM/HAR（`har-1.1.0`）版本同步；配套 Podspec 同步 `1.1.0` 以符合 Native 渠道合同，不代表已发布 Git Pod。
- 宿主负责 WebView 适配、上传和临时文件消费；迁移见[接入指南](docs/接入指南.md#110-接入与迁移)。源码、制品、远程消费与真机验收分别确认，旧 Tag/checksum 保留。

## Native 1.0.2 / HAR 1.0.3

- iOS Git Pod 使用 `native-1.0.2`，HAR/OHPM 使用 `har-1.0.3`；Maven 保留 `1.0.2`，不重发未修改的 KMP 产物。
- Renderer 版本由宿主选择：Pod 声明 `>= 2.29.1, < 3.0`，HAR 声明 `^2.29.1`；范围不代替实际消费验证。
- 旧 Tag/归档/摘要保持不变；发布与精确公开消费状态见对应 Release，设备验收单独记录。

## 1.0.1 - 2026-10-25

- 为本轮最新 dev 配套候选使用新版本，保留既有 1.0.0 标签和制品摘要；源码验证、制品生产与公开消费重新执行，当前尚未发布。

## 1.0.0（未发布）

- Maven、iOS Pod 与 OHPM 统一版本为 1.0.0；同仓模块使用同版，Kuikly 配套保持 2.29.1。
- 本地源码/产物消费与设备、远程发布验收分别记录；不覆盖旧标签或修改历史发布字节。

## 0.1.8（发布候选，2026-10-08）

修复 iOS 文件读取输入预算、取消与文件名一致性；Android MediaStore 提交需恰好更新一行。Swift 配套 native-0.1.4，HAR 0.1.6 沿用。

## 0.1.7（2026-10-08）

- 精简Android Picker单实现层；补正常完成后的重复回执隔离测试；明确dispose为终态。
- 更新功能、测试覆盖与平台差异文档；设备业务验收范围保持明确。

## 未发布：Maven/HAR 0.1.5，Swift native-0.1.3

修复现代 Android Picker 启动清理、相机跨实例文件隔离和 maxCount 1..500 合同。保存继续写原字节：Android API28+ 严格拒绝 ImageDecoder partial，API24–27 与 Swift 对 PNG/JPEG/WebP 检查标准结束边界后小尺寸实际解码；HAR 实际解码并释放小 PixelMap。修复可读尺寸但缺少像素的截断输入误入授权/保存。Swift 采用独立不可变 tag/revision `native-0.1.3`，不重用仅提供 HAR 的历史 `0.1.3` tag；此仓库不提供 CocoaPods podspec。候选均未发布，远程消费及设备验收另行记录。

## HAR 0.1.3

拍照/保存临时路径改用实例 UUID 加请求序号，防止同毫秒跨页面覆盖或清理另一请求文件。目录、finally 释放和桥接契约保持。

| 渠道 | 本轮消费版本 | 状态 |
| --- | --- | --- |
| HarmonyOS HAR | 0.1.3 | 已发布且下载 SHA/API22 独立编译通过；Registry 审核中 |
| Maven core/Kuikly | 0.1.2 | 生产 Kotlin 未变，沿用已验精确远程版本 |
| Swift Package GycMedia | 0.1.2 | 原生 Swift 未变，沿用已验精确消费版本 |

0.1.3 标签只发布更新后的 HAR，不提供 Maven 0.1.3；JitPack 使用 Maven 0.1.2。


历史版本与验证范围见 [Releases](https://github.com/gycrosskit/media/releases)；真实消费与 Registry 状态见本轮发布验收。
