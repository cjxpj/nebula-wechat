# 微信机器人

基于微信 iLink Bot 协议的微信机器人库：扫码登录 + HTTP 长轮询收发私聊消息，收到消息后执行账号词库并回复。

- 版本：1.0.0
- 适配版本：6（引擎词库 API 代次；不一致会提示更新库或引擎）
- 地址：`github.com/cjxpj/nebula-wechat`

## 引入

```n
$引入 微信机器人$
```

库在服务器启动广播时按配置节注册面板事件并拉起各账号长轮询；面板保存配置或扫码添加后即时生效，新增账号无需重启服务。

## 配置

账号节名是 `微信` / `微信2` / `微信3` / …，位于 `private/system/config/微信.yaml`：

```yaml
微信:
  启用: true
  词库: private/bot/wechat
  令牌: <bot_token>
  机器人ID: <ilink_bot_id>
  用户ID: <ilink_user_id>
  接口地址: https://ilinkai.weixin.qq.com
  备注: 我的微信机器人
  调试打印: false
  默认联系人启用: true
```

| 键 | 含义 |
| --- | --- |
| `启用` | `true` 才启动长轮询并处理消息 |
| `词库` | 账号词库目录：执行 `dic/**.n` |
| `令牌` | 扫码登录获得的 `bot_token`（Bearer 令牌） |
| `机器人ID` / `用户ID` | 扫码返回的 `ilink_bot_id` / `ilink_user_id` |
| `接口地址` | iLink 网关地址，默认 `https://ilinkai.weixin.qq.com`；扫码返回 `baseurl` 时自动使用 |
| `备注` | 面板展示用备注名 |
| `调试打印` | 打印收消息 / 连接 / 失败等明细日志 |
| `默认联系人启用` | 新联系人默认是否放行消息，缺省 `true` |

只要账号配了 `词库`，启动 / 保存时就会补齐骨架：`<词库>/dic` 不存在时创建并写入 `资源/微信默认词库.n` 的 `dic.n`；词库根目录原本不存在时再补空 `admin.txt`。目录已存在则完全不碰，未启用账号也会补齐。

面板左侧「设置 → 对接机器人 → 微信机器人」点击右上角「添加」，可在「手动填写 / 扫码一键添加」之间切换：扫码会向 `ilinkai.weixin.qq.com` 申请登录二维码，用手机微信扫码并确认（必要时输入手机显示的数字验证码），确认后自动保存 `token` / `bot_id` / `user_id` / `base_url` 并启用建立长轮询。面板内还可在「机器人 / 词库 / 联系人」三个标签间切换：词库开关、删除、编辑与联系人开关 / 手动添加均即时生效。

## 用户词库变量

```n
%来源%                    // 固定为「私聊」
%QQ% %qq%                 // 发送者用户 ID（与 %微信% / %wxid% 同值）
%微信% %wxid%             // 发送者用户 ID
%昵称%
%主人%                    // admin.txt 命中，否则 null
%MsgId% %消息ID%          // 当前消息 ID
%消息类型%                // text / image / voice / file / video
%引用ID% %引用内容%       // 引用消息的 ID 与摘要
%微信附件%                // 本次消息 item_list 数组 JSON（含媒体 CDN 信息）
%微信当前节% %微信当前词库% %微信当前用户% %微信当前令牌%
```

非文本消息的正文按 iLink 约定变为 `[图片]` / `[语音]` / `[文件] <文件名>` / `[视频]`；语音若带转写文本则直接用转写文本。

## 回复与主动发送

正文直接输出会自动作为回复发给当前用户；带图 / 文件 / 主动补发时直接用裸名函数（分发链路把 `接口/机器人函数.n` 里带 `@$机器人函数$` 的函数一键注入，无需自己 `$引入`）：

```n
$发送文本 你好$
$发送图片 database/test.png 图片说明$
$发送文件 database/test.txt 文件说明$
$发送视频 1.mp4 看视频$
$私聊 用户ID 主动消息$
$发送给 用户ID 主动消息$
$私聊图 用户ID database/test.png 图片说明$
$私聊文件 用户ID database/test.txt 文件说明 文件名.txt$
$图片 1$          // 下载当前消息第 1 张图片并解密，返回本地文件路径
$下载媒体 1$      // 下载当前消息第 1 项媒体
$正在输入 1$      // 1 开始输入，2 结束输入
```

说明：

- 当前消息回复可显式调用发送函数；直接用词条正文输出时，输出内容会被自动发送。输出里的 `±img=图片源±` 会被识别为图片消息，其余文本作为说明先发。
- 图片源支持 data URL / http(s) 链接 / 本地路径。
- 主动发送（`$私聊` 等）必须使用该用户此前给机器人发过消息时缓存的 `context_token`；没有缓存的用户无法冷启动主动推送。
- 媒体上传走 `getuploadurl` + CDN AES-128-ECB 加密上传，下载走 CDN AES-128-ECB 解密；文件缓存在 `private/tmp/wechat/`。

完整函数清单见本库 `管理面板/文档/函数/`。

## 面板事件

| 事件 | 说明 |
| --- | --- |
| `wechat_list` / `wechat_status` | 各账号配置与连接状态（启用、在线、词库、最近事件、错误） |
| `wechat_add` | 分配下一个账号节名并写入默认配置（未启用） |
| `wechat_save` | 保存账号配置并即时重载该账号（启停 / 重连 / 不打断未变更账号） |
| `wechat_delete` | 停止轮询、移除登记并删除配置节 |
| `wechat_reload` | 按 `section` 重载单个账号，缺省重载全部 |
| `wechat_dic_list` / `wechat_dic_toggle` / `wechat_dic_delete` | 词库文件列表、启用开关与删除 |
| `wechat_contact_list` / `wechat_contact_toggle` / `wechat_contact_toggle_all` / `wechat_contact_add` / `wechat_contact_del` / `wechat_contact_default_set` | 联系人列表、开关、增删与默认开关 |
| `wechat_qr_create` | 申请微信登录二维码，返回 `qrcode` / `url` / `matrix` / `interval` |
| `wechat_qr_poll` | 轮询扫码状态（`pending` / `scaned` / `need_verifycode` / `expired` / `confirmed` 等）；`confirmed` 返回 `token` / `bot_id` / `user_id` / `base_url` |
| `wechat_sandbox_run` | 合成消息执行词库并捕获发送内容（面板「机器人测试」页） |
| `wechat_funcs` | 列出指定词库触发词 |

## 数据目录

```text
private/bot/wechat/                         # 默认账号词库目录
private/bot/wechat/dic/                     # 账号词库文件（*.n）
private/bot/wechat/词库开关.json            # 词库启用开关表（{文件名: 是否启用}）
private/bot/wechat/联系人_<节>.json         # 联系人记录（用户 ID → 记录）
private/bot/wechat/联系人开关_<节>.json     # 联系人启用开关表
private/bot/wechat/上下文令牌_<节>.json     # 用户 ID → 最近 context_token
private/bot/wechat/游标_<节>.txt            # getupdates 游标
private/system/config/微信.yaml             # 微信 / 微信2 / … 账号配置
```

## 子包 / 模块

| 路径 | 说明 |
| --- | --- |
| `配置/main.n` | 数据根、配置读取、默认词库目录 |
| `协议/main.n` | 长轮询、消息解析、去重、联系人 / 词库开关、分发、扫码登录 |
| `状态.n` | 模块状态表（统计、sandbox、上下文）与账号实例表（上线 / 下线 / 机器人键） |
| `接口/main.n` | 类 `微信` 的构造、配置、请求、沙箱与响应校验 |
| `接口/媒体.n` | CDN 媒体上传 / 下载、AES-128-ECB 加解密、图片 / 文件 / 视频发送 |
| `接口/发送.n` | 类 `微信` 的文本 / 语音发送、应答输出与输入状态 |
| `接口/机器人函数.n` | 带 `@$机器人函数$` 的账号词库注入函数 |
| `main.n` / `注册管理面板.n` | 库入口（初始化、账号应用、广播注册）/ 面板事件处理 |
| `资源/微信默认词库.n` | 新账号默认词库模板 |
