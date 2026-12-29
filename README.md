# 恐龙火箭算术营 — Android 安装包自动更新发布源

本公开仓库仅作为 **《恐龙火箭算术营》（`com.wowo.dinomath`）** 应用内自动检查更新与覆盖升级的**纯二进制发布源（Binary-Only Release Feed）**：

- **仅包含**：经正式证书（V2 / V3）编译签名后的 Android `.apk` 安装包（托管于单提交孤儿分支 `release-assets`，避免历史二进制体积膨胀）与版本元数据清单 [`latest.json`](./latest.json)。
- **绝不包含**：任何应用源代码、构建脚本、签名私钥证书（`.p12` / `.keystore`）或密钥口令。

---

## 📦 当前最新发布版本

| 字段 | 当前值 |
| :--- | :--- |
| **应用名称** | `恐龙火箭算术营` |
| **Android 包名** | `com.wowo.dinomath` |
| **最新版本号** | `v1.1.0`（`versionCode: 2`） |
| **安装包大小** | `27,443,963` 字节（约 `26.17 MB`） |
| **SHA-256 校验值** | `87779498f1ffd5179bb54dc5eac3e23e8c468104736296598aeb367801761625` |
| **发布时间（UTC）** | `2026-12-29T07:32:32Z` |
| **直接下载地址** | [`wowo-dinomath-v1.1.0-release.apk`](https://raw.githubusercontent.com/jiem88/wowo-math-releases/release-assets/wowo-dinomath-v1.1.0-release.apk) |

### 本次更新说明

- 新增应用内“关于与检查更新”功能，支持一键检查新版本、实时下载进度展示与无损覆盖安装
- 首页顶栏新增版本号入口，联网启动时后台静默检测新版并亮小红点提醒（离线做题零干扰）
- 内置安装包 SHA-256 与包签名架构双重校验，升级 100% 保留星星、恐龙伙伴、勋章与打卡存档

---

## 🔗 客户端更新清单端点

- **主清单接口（GitHub REST Raw）**：`https://api.github.com/repos/jiem88/wowo-math-releases/contents/latest.json?ref=main`
- **备用清单地址（GitHub Raw CDN）**：`https://raw.githubusercontent.com/jiem88/wowo-math-releases/main/latest.json`
