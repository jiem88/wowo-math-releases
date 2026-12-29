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
| **最新版本号** | `v1.0`（`versionCode: 1`） |
| **安装包大小** | `27,427,458` 字节（约 `26.16 MB`） |
| **SHA-256 校验值** | `fe17b94080ab22db53e13ddc9ba4aa390af36d056f8c3cb366966c4d9f6af4d5` |
| **发布时间（UTC）** | `2026-12-29T04:20:00Z` |
| **直接下载地址** | [`wowo-dinomath-v1.0-release.apk`](https://raw.githubusercontent.com/jiem88/wowo-math-releases/release-assets/wowo-dinomath-v1.0-release.apk) |

### 本次更新说明

- v1.0 纯离线基线版本（内置 258 条离线普通话语音与希沃 W3S 横屏沉浸全屏适配）

---

## 🔗 客户端更新清单端点

- **主清单接口（GitHub REST Raw）**：`https://api.github.com/repos/jiem88/wowo-math-releases/contents/latest.json?ref=main`
- **备用清单地址（GitHub Raw CDN）**：`https://raw.githubusercontent.com/jiem88/wowo-math-releases/main/latest.json`
