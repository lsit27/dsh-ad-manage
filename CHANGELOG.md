# 版本更新日志（CHANGELOG）

本插件采用语义化版本 `主版本.次版本.修订号`（Major.Minor.Patch）。

## 1.1.0 — 2026-11-30

多角色（AD 协议 / 安全审计 / 前端 / 运维架构）交叉审查后的修复版本。以下条目均为审查中确证、可在真实 AD 环境复现的问题。

### 修复：会导致真实域不可用的缺陷

- **LDAP 分页控件未发送**：`PagedResultsControl` 之前被放进 `search()` 的 options，ldapjs 3.x 实际签名是 `search(base, options, controls, cb)`，控件被静默忽略 → AD 以 `MaxPageSize(1000)` 作 sizeLimit，对象数超过即报「超出服务器端条目数量限制」。现改为第 3 参数传递。
- **分页 cookie 读取位置错误**：原读 `controlValue.cookie`（3.x 已改为 `value.cookie`），恒取不到 cookie → 永远只有第一页且不报错。现两处兼容读取。
- **OU 重命名必然失败**：调用了 ldapjs 3.x 不存在的 `client.rename`。现改用 `modifyDN`。
- **移动用户/计算机必然失败**：`modifyDN(name, newName, controls, cb)` 参数错位，父 DN 被当作 controls 校验抛错。现按「新 RDN + 新父 DN」拼装。
- **重置密码在 AD 上不可用**：原写 `userPassword`（AD 只认 `unicodePwd`，UTF-16LE 且需加密通道）。现按 AD/OpenLDAP 分支处理并支持回退。
- **新建用户带空字符串属性被 AD 拒绝**：`mail/mobile/department/...` 空值会触发 `invalidAttributeSyntax`。现统一 `compactAttrs()` 过滤空值与空数组。
- **新建组写只读构造属性**：`groupScope` 不可写，改建组/改组都写 `groupType`（全局/通用/域本地安全组）。
- **新建计算机缺 `sAMAccountName`**：AD 计算机登录名必须是 `NAME$`，缺失无法入域。已补齐。
- **UPN 硬编码 `example.com`**：改为从 `baseDN` 推导真实域名后缀。
- **新建用户默认启用且无密码**：改为默认禁用（514），待重置密码后再启用。
- **GPO 启停位语义错误**：`flags` 是 `bit0=用户配置禁用 / bit1=计算机配置禁用 / 3=全部禁用`，原来只翻转 bit0，导致「禁用」后计算机侧策略仍生效。现同时清/置两位并回读校验。
- **GPO 链接选项位写反**：`gPLink` 的 `;0`=启用（并非「强制」）、`;1`=链接禁用、`;2`=强制；阻断继承来自容器 `gPOptions` bit0。已按真实语义解析并展示。
- **GPO 回读缺 `flags`/`description`**：保存后状态恒显示「已启用」。现使用完整属性集。
- **LDAP 错误码映射失效**：ldapjs 3.x 的 `code` 是数值，原按字符串比较全部落到 `UNKNOWN`。现按 resultCode 数值表映射并补中文提示（50 权限不足、66 非叶子节点、68 已存在等）。
- **账号状态变更可能写坏 UAC**：读不到 `userAccountControl` 时原按 0 计算，会写出非法组合。现在读取失败即拒绝，并回读校验（保留 `DONT_EXPIRE_PASSWORD` 等其它位）。
- **按名称定位对象可能查不到**：定位改为从域根搜索，避免 `baseDN` 配成单个 OU 时「搜索成功但 0 条」。

### 修复：安全与合规

- **凭据回显**：`domainConfig.list/get/save/setActive` 不再返回明文 `bindPassword`，改为 `hasBindPassword` 标记；前端留空即表示不修改（服务端沿用已存密文）。
- **路径穿越**：`skills.get` 原先只拦字面量 `..`，可读取插件根下的 `.data/.key`（AES 主密钥）。现限定在 `skills/` 目录内且仅允许 `.md`/`.json`。
- **备份恢复越权**：`market.rollback`/`store.restore` 接受任意绝对路径，可用伪造备份覆盖审计与配置、甚至替换密钥。现只允许 `.data/backups` 下的备份，且永不恢复 `audit.json`/`operations.json` 与密钥。
- **列表接口缺鉴权**：`directory.listUsers/listComputers/listGroups/listOUs/listGPOs` 等 8 个读取接口漏加 guard，未授权即可拖库。已补齐 `object.read`。
- **RPC 入口加固**：`/api/dm-rpc` 现要求 `Content-Type: application/json`（阻断 text/plain 盲 CSRF）、拒绝跨站 `Origin`/`Sec-Fetch-Site`、请求体上限 1 MiB。
- **DN 注入**：新增 RFC 4514 `escapeDN()`，建用户/计算机/组/OU 时不再复用 filter 转义函数（原实现漏掉 `, + " < > ; =` 与首尾空格）。
- **审计失败留痕**：RBAC 拒绝与操作失败现在也写入审计（原先只记成功），并修正 `target` 被对象污染成 `[object Object]` 的问题。

### 修复：界面与稳定性

- **组策略页签点选 OU 白屏**：模块级列定义里调用了组件作用域的 `t()`，选中 OU 后抛 `ReferenceError` 使整页崩溃。渲染逻辑移入组件内。
- **新增 ErrorBoundary**：任一页面渲染异常不再整页白屏，显示可恢复的错误面板；组件缺失时降级不崩。
- **修复移动/绑定弹窗的 OU 树**：加载改到副作用中（原在渲染期调用 setState），并加卸载保护与失败重试；切域后自动刷新。
- **GPO 解绑字段名错误**：原读不存在的 `row.links`，导致目标 OU 回退成 GPO 自身 DN。现读 `gpoLinks`/`linkedOUs`。
- **批量操作跨类型误删**：计算机/组/OU 页的批量删除原统一调用 `deleteUser`。现按页签映射正确方法。
- **组弹窗成员永远为空**：成员数据写入 dialog 但渲染读 form。改为受控 prop。
- **列表请求竞态**：快速切换 OU/页签时旧响应会覆盖新结果。加入请求序号丢弃过期响应。
- **列表分页失效**：`total` 原被覆盖为当前页行数，导致永远只有 1 页、400+ 用户的域看不到第 2 页。现使用服务端真实总数。
- **缓存被当页数据污染**：实时查询原会把当前页 20 条写回全量缓存，搜索一次后列表只剩几条。缓存现在只由同步任务全量写入。
- **写操作后不刷新列表**：用户/计算机/组/OU/GPO 的增删改后自动失效对应缓存。
- **行内操作误触行选中**：操作列点击不再冒泡到行。
- **RPC 无超时**：域控不可达时按钮永久 loading。前端加 45s 超时。

### 已知限制（本次未处理，需后续版本）

- LDAPS/StartTLS 仍默认 `rejectUnauthorized: false`（企业自签证书场景）。尚未提供 `certMode: strict|pin|trust` 配置项，中间人风险需在受控内网使用。
- `defaultRole` 仍默认为 `admin` 以便开箱可用；生产环境请通过插件 Config 收紧为 `viewer`/`operator`。
- 组成员未处理 AD 的 `member;range=` 分段（>1500 成员）与主组（`primaryGroupID`）。
- GPO 创建仅建目录对象，SYSVOL 策略文件需在域控侧补齐。
- 本地缓存无 TTL 与 PII 加密；缓存文件与密钥同目录（建议用 `DSL_AD_DATA_DIR` 外置）。

## 项目更名（1.0.0 未对外发布前）

- 项目 / npm 包名 / DSH 插件 ID：`@local/ad-ldap-domain-manager` → **`dsh-ad-manage`**
- 离线安装包：`dist/dsh-ad-manage-1.0.0.tgz`
- 界面品牌名统一为中文名 **AD/LDAP 域管理插件**（侧栏、页面标题、市场展示一致）
- DSH 技能名保持 `ad-domain-management` 不变（避免破坏已安装技能的引用）

> 升级提示：包名/插件 ID 变更后需重新安装一次——
> `dsh plugin --profile <name> remove @local/ad-ldap-domain-manager`，再
> `dsh plugin --profile <name> add <本目录>`，然后重启 DSH。

## 1.0.0 — 2026-11-23

首个正式发布版本。

### 新增
- 域连接可视化配置：地址、端口、SSL/StartTLS、绑定 DN/密码、基准 DN、超时、分页大小，一键测试连接。
- 多套域配置管理与切换；敏感信息 AES-256-GCM 加密存储。
- 域用户全生命周期管理：新建、编辑、重置密码、启停、解锁、移动 OU、删除、查看所属组。
- 域计算机管理：新建、编辑、移动、删除、启停。
- 域组管理：安全组/分发组区分、成员增删、组成员清单。
- OU 树形导航与联动过滤；新建/重命名/移动/删除。
- GPO 读取、详情、启停、绑定/解绑（不编辑策略规则内容）。
- 全局检索、操作审计日志、RBAC 角色权限、高危操作二次确认。
- dsmarket 对接：搜索、详情、版本历史、兼容性校验、在线更新（更新前备份、失败回滚）、灰度渠道、授权校验、操作记录、下架后已装可用。
- LDAP/AD 双驱动（ldapjs + mock 演示驱动），分页查询，统一中文错误码。

---

## 更新日志模板（供后续版本使用）

```
## X.Y.Z — YYYY-MM-DD

### 新增
- 

### 变更
- 

### 修复
- 

### 兼容性风险
- （主版本升级时说明，例如：1.x → 2.x 配置格式变更，建议先在测试环境验证）

### 更新类型
- [ ] 可选更新
- [ ] 强制更新
- [ ] 重大版本（需确认兼容性风险）
```
