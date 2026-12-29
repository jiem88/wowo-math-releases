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
| **最新版本号** | `v1.2.0`（`versionCode: 3`） |
| **安装包大小** | `27,911,595` 字节（约 `26.62 MB`） |
| **SHA-256 校验值** | `a1ddafd890e9e0afda9a1b62631610e4dac8ca290dece0cd271ee10458af1e4b` |
| **发布时间（UTC）** | `2026-12-29T08:42:11Z` |
| **直接下载地址** | [`wowo-dinomath-v1.2.0-release.apk`](https://raw.githubusercontent.com/jiem88/wowo-math-releases/release-assets/wowo-dinomath-v1.2.0-release.apk) |

### 本次更新说明

- 新增“太空补给站”节日与 11.21 专属生日离线惊喜礼盒，断网启动也能准时收到霸王龙小宝的节日祝福
- 支持云端免升级动态空投星星、免充能恐龙蛋、恐龙饼干与酷炫装扮奖励
- 礼物恐龙蛋满能量免做题即拆即孵（不占每日孵化上限），全程严守做题零弹窗干扰

---

## 🔗 客户端更新清单端点

- **主清单接口（GitHub REST Raw）**：`https://api.github.com/repos/jiem88/wowo-math-releases/contents/latest.json?ref=main`
- **备用清单地址（GitHub Raw CDN）**：`https://raw.githubusercontent.com/jiem88/wowo-math-releases/main/latest.json`
- **动态礼包清单端点（`gifts.json`）**：`https://api.github.com/repos/jiem88/wowo-math-releases/contents/gifts.json?ref=main`（备用 CDN：`https://raw.githubusercontent.com/jiem88/wowo-math-releases/main/gifts.json`）
