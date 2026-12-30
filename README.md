# ai520-ops

ai520（`com.tsy.tidy`）的**云端配置仓**。只放两个东西：作者设备的手机改配置 → 提交 `ops.json` → 所有客户的 App 双通道拉取。

## 文件

| 文件 | 作用 |
|---|---|
| `ops.json` | 唯一真源。开关、名单、台账、批次、邀请关系、权益矩阵全在这一个文件里。一次提交 = 原子生效 |
| `README.md` | 本页 |

## 客户端怎么拉（双通道，取 `rev` 大的那份）

```
https://cdn.jsdelivr.net/gh/tvbox342078879/ai520-ops@main/ops.json
https://raw.githubusercontent.com/tvbox342078879/ai520-ops/main/ops.json
```

写完立刻打一次 purge 让 jsDelivr 立刻刷新：

```
https://purge.jsdelivr.net/gh/tvbox342078879/ai520-ops@main/ops.json
```
返回 `{"status":"finished"}` 即已刷新；被限流会返回 `pending`，此时以 raw 通道为准。

## 字段速查（完整定义见方案 §3）

| 字段 | 含义 |
|---|---|
| `rev` | 自增版本号。**每次提交必须 +1**，客户端只取大的那份 |
| `owners` | 作者设备号，全权 |
| `admins` | 被授权的设备号，只能写 `licenses` |
| `revoked` | 封禁设备号，命中即全锁 |
| `policy.updateEnabled` | 是否提示/下载新版（**不影响配置拉取**，封禁照常生效） |
| `policy.force` | 低于 `minVersion` 是否硬锁（优先级高于 `updateEnabled`） |
| `policy.minVersion` | versionCode 门槛 |
| `policy.trialDays` | 新装体验天数 |
| `policy.contact` | 到期弹窗里的联系方式（建议留空，改跳反馈通道） |
| `labels` / `features` / `matrix` | 档位显示名 / 功能点中文名 / 权益矩阵（每行六格：guest,trial,plus,pro,ultra,owner） |
| `licenses` | 台账，一设备一行 |
| `batches` | 邀请码批次；码值由「批次号+序号」拼出，不存明文码 |
| `referrals` | 一级邀请关系，只读 |

## 三条硬规矩

1. **`rev` 必须单调递增**。改内容不涨 `rev`，客户端会认为旧缓存更新而拒收。
2. **fail-closed**：客户端拉不到、解析失败、字段缺失，一律按"不可信"处理（降级为最保守的权限），不得 fail-open。
3. **隐私红线**：本文件公开可读。`note` 只写代号（`A`、`文山-1`），**禁止写真实姓名、微信、手机号**。`licenses[].device` 是设备号本身，不是人名。

## 首次部署注意

`owners` 里现在是示例值 `7K2-9QD4-RX`。**上线前必须换成作者真实设备号**，否则作者设备拿不到 OWNER 权限（其它人也不受影响，因为拿不到 OWNER 就是最保守档）。
