# 更新日志

## 1.1.2

- HarmonyOS HAR 候选（未发布）。最低兼容版本调整为 HarmonyOS 5.0.2（API 14），目标版本保持 API 22。

## 1.1.1

- HAR 最低兼容版本降至 HarmonyOS 6.0.0（API 20），目标版本仍为 6.0.2（API 22）。
- 原始文件选择、媒体租约和旧图像 API 沿用 1.1.0。

## 1.1.0

- 新增三端原始文件／媒体选择，交付 URI/URL、元数据与资源释放合同；旧图像选择 API 保留数量及 32 MiB 聚合预算。
- Maven、Swift Package `GycMedia`（`native-1.1.0`）与私有 OHPM/HAR（`har-1.1.0`）版本同步；配套 Podspec 同步 `1.1.0` 以符合 Native 渠道合同，不代表已发布 Git Pod。
- 宿主负责 WebView 适配、上传和临时文件消费；迁移见[接入指南](../../docs/接入指南.md#110-接入与迁移)。源码、制品、远程消费与真机验收分别确认，旧 Tag/checksum 保留。

## Native 1.0.2 / HAR 1.0.3

- iOS Git Pod 使用 `native-1.0.2`，HAR/OHPM 使用 `har-1.0.3`；Maven 保留 `1.0.2`，不重发未修改的 KMP 产物。
- Renderer 版本由宿主选择：Pod 声明 `>= 2.29.1, < 3.0`，HAR 声明 `^2.29.1`；范围不代替实际消费验证。
- 旧 Tag/归档/摘要保持不变；发布与精确公开消费状态见对应 Release，设备验收单独记录。

## 1.0.2 - 2026-10-27（待发布）

- HAR/OHPM 版本与 Maven 1.0.2 对齐，业务 API、Kuikly 2.29.1 依赖及 API 22 平台合同保持不变。
- 新构建与独立 ArkTS 消费分别验证，不复用旧 HAR 字节或覆盖历史发布。

## 1.0.1 - 2026-10-25

- 为本轮最新 dev 配套候选使用新版本，保留既有 1.0.0 标签和制品摘要；源码验证、制品生产与公开消费重新执行，当前尚未发布。

## 1.0.0（未发布）

- Maven、iOS Pod 与 OHPM 统一版本为 1.0.0；同仓模块使用同版，Kuikly 配套保持 2.29.1。
- 本地源码/产物消费与设备、远程发布验收分别记录；不覆盖旧标签或修改历史发布字节。

## 0.1.6（待发布候选）

选图原始/输出总量维持 32 MiB，超限返回 too_large，配套 Maven 映射为 Failed(limitExceededMessage)；取消、权限和保存 INVALID_CONTENT 协议保持。

## 0.1.5

保存先核对 PNG/JPEG/WebP 结束边界并实际解码/释放小 PixelMap，再写原字节；取消/销毁不进入授权或文件写入。非法文件名前缀类型前置返回 invalid_content。maxCount合同为1..500。

## 0.1.3（prerelease）

- 拍照/保存的临时文件使用实例 UUID 加请求序号，避免同毫秒跨实例覆盖或清理另一请求。
- Kuikly requestId、32 MiB 与生命周期契约不变，配套 Maven/Swift 使用已验 0.1.2。

## 0.1.2（候选）

- pick/save 使用 requestId 隔离；cancel 结束自有等待并阻止后续读写，旧系统 Picker 返回前保持忙状态。
- 销毁取消全部自有请求，文件与图像对象在收尾时释放。
- Base64 decode、原图合计和压缩输出合计均在前置边界限制 32 MiB。

## 0.1.0

- 系统选图、拍照、按需 JPEG 压缩和保存相册。
