# U-NEXT 连接诊断

检测本机到 U-NEXT 各服务节点的连通性、出口地区与播放能力。

## 检测项

- 节点连通：video.unext.jp / cc.hnext.jp / account.unext.jp / license.unext.jp / static01.ca.unext.jp / napi.unext.jp
- 出口 IP 与国家判定（JP / 非 JP）
- Widevine DRM 可用性
- HTTPS 环境

## 背景

U-NEXT 的地区限制由服务端按请求来源 IP 判定。客户端 GraphQL 请求中的 `disableRegionCheck` 参数固定为 `false`，无法通过改客户端绕过。

非日本 IP 的典型表现：首页可打开，但登录后播放失败，播放接口返回 `REGION_ERROR`（播放器错误码 `-106`）。

中国大陆直连 `video.unext.jp` 会 TCP 超时。
