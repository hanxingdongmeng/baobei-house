# 知安 · ZhiAn（双人报备）

出门说一声，回家有回应。两人绑定后互相报备、花费申请、审批 / 驳回 / 申诉，另有社区、签到成长、双人打卡、兑换商店和背包。所有数据存在 Supabase 云端，换手机、换浏览器登录同一账号都还在。

- 前端：React 18 + Vite 5 + TypeScript + Tailwind CSS + lucide-react
- 后端：Supabase（Auth 邮箱密码 / Postgres + RLS / Realtime / Storage / Edge Function）
- 无 mock、无假数据、无 localStorage 业务存储（本地只存登录会话和界面偏好）
- 登录页没有任何示例账号 / 演示账号 / 默认密码 / 一键体验入口

线上地址：https://hanxingdongmeng.github.io/baobei-house/

- 移动端底部导航固定一行 5 格：首页 / 报备 / 悬浮「＋」发布 / 社区 / 我的；审批入口移到首页待审批胶囊、报备页「全部 / 待审批 / 我发起的」分段和铃铛角标
- 报备支持「标准报备 / 极速报备」双模式、图片语音上传与失败重试、草稿、提交预览、详情页补充信息
- 外观主题：默认柔和 / 苹果液态玻璃（Liquid Glass），本地即时生效并同步 `profiles.ui_theme`

---

## 1. 本地运行

```bash
npm install
cp .env.example .env      # 填 VITE_SUPABASE_URL / VITE_SUPABASE_ANON_KEY
npm run dev               # http://localhost:5173
npm run build             # 产物是单文件 dist/index.html（vite-plugin-singlefile）
```

## 2. 数据库迁移（按顺序执行）

在 Supabase 控制台 → SQL Editor 里依次执行：

| 文件 | 内容 |
| --- | --- |
| `0001_init.sql` | profiles / pairs / pair_members / reports / report_replies / appeals / notifications，专属码唯一约束、RLS、状态机 RPC、Realtime |
| `0002_storage.sql` | Storage：avatars（公开读）、report-media（私有，仅关系双方） |
| `0003_expense_and_media.sql` | 报备媒体（多图 / 语音）与花费字段、`create_report_v2`、私有媒体策略、社区桶 |
| `0004_community.sql` | 社区帖子 / 评论 / 点赞 / 媒体、`sensitive_words`、`filter_sensitive_text`、安全视图、社区 RPC |
| `0005_gamification.sql` | 钱包、签到、双人打卡、连续天数、商店、背包、流水、`game_configs` 与全部成长 RPC |
| `0006_community_reports.sql` | 社区举报表与 RLS |
| `0007_email.sql` | `email_preferences` / `email_outbox` / `email_logs`、邮件触发器 |
| `0008_email_reason_fix.sql` | 把驳回 / 申诉理由补写进邮件队列 payload |
| `0010_reports_v3.sql` | 报备增强：`is_quick_mode` / `urgency` / `is_all_day` / `expected_return` / `alone` / `supplemented_at`、`profiles.ui_theme`、`set_ui_theme`、`create_report_v3`、`create_quick_report`、`update_report_details`、`pending_approval_count` |

也可以装 Supabase CLI 后 `supabase db push`。`supabase/seed.sql` 只保留敏感词与商店商品，社区示例帖已移除；生产环境不要执行。

需要清空历史社区测试内容时执行 `supabase/cleanup_community_test_data.sql`（只针对测试邮箱的帖子，级联删评论 / 点赞 / 媒体 / 举报，不影响真实用户与报备）。

### 关键表与约束

- `profiles`：昵称、简介、头像、6 位专属码（`unique`）
- `pairs` / `pair_members`：绑定关系与双方身份，状态 `pending/active/ended`
- `reports`：`category(report|expense)`、金额 `numeric(12,2)`（>0 且两位小数）、币种、用途、商户、支付方式、`receipt_media`、`voice_path/duration`、图片；状态 `pending/approved/rejected/appealing/appeal_approved/appeal_rejected`
- `report_replies`、`appeals`、`notifications`（`ref_kind/ref_id` 用于跳转社区）
- `community_posts / community_comments / community_likes / community_comment_likes / community_media / community_events / community_reports`
- `sensitive_words`（仅 service_role 可维护）
- `user_wallets / daily_checkins / pair_daily_checkins / pair_streaks / shop_items / user_inventory / coin_transactions / exp_transactions / item_usage_logs / user_effects / game_configs`
- `email_preferences / email_outbox / email_logs`

### 状态机全部在服务端

审批、驳回、申诉、裁决、撤回、取消、完成、签到、打卡、兑换、道具使用都走 `security definer` RPC（`approve_report`、`reject_report`、`appeal_report`、`decide_appeal`、`daily_checkin`、`pair_daily_checkin`、`redeem_shop_item`、`use_item`、`create_community_post`、`create_community_comment` …），前端不能直接 `update status / coins / exp / quantity`。RLS 保证「只能读写自己参与的绑定关系与报备」，改 URL 看别人的数据会返回空结果。

## 3. Storage 与 Realtime

- Bucket：`avatars`（公开读，只写自己目录）、`report-media`（**私有**，仅本人或同一条 active 关系的另一方，读时用 6 小时签名链接）、`community-images`、`community-voice`（公开读，只写自己 `<uid>/`）
- Realtime 已订阅：`reports`、`report_replies`、`appeals`、`notifications`、`pairs`、`pair_members`、`community_events`、`user_wallets`、`pair_daily_checkins`、`pair_streaks`
- 社区用 `community_events` 广播「有新内容」信号（不含正文），页面收到后重新拉取，避免通过 Realtime 泄露未过滤原文

## 4. 邮件通知（Edge Function）

邮件只在服务端发：数据库触发器把事件写进 `email_outbox`，Edge Function 异步消费。

```bash
supabase functions deploy send-email --no-verify-jwt
supabase secrets set RESEND_API_KEY=re_xxxxxxxx
supabase secrets set MAIL_FROM="知安 <no-reply@yourdomain.com>"
supabase secrets set APP_BASE_URL="https://hanxingdongmeng.github.io/baobei-house/"
supabase secrets set CRON_SECRET="一串足够长的随机字符串"
# 手动或定时触发（cron 每分钟一次即可）
curl -X POST "https://<ref>.functions.supabase.co/send-email" -H "x-cron-secret: $CRON_SECRET"
```

- 触发场景：新报备 / 花费申请（发给审批人）、通过 / 驳回（发给发起人）、申诉发起与申诉结果、社区评论回复（默认关闭）
- 幂等：`idempotency_key` 唯一，同一事件同一收件人只排一次
- 发送前复核：`email_recipient_allowed()` 校验关系是否仍 active、报备是否还在
- 失败重试：指数退避，最多 4 次，结果写 `email_logs`
- 用户关闭开关：入队时直接 `skipped`，消费时再查一次偏好
- 密钥只存在于 Edge Function Secrets，前端只有 `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY`

## 5. 部署前端

Vercel：导入仓库 → Build Command `npm run build` → Output `dist` → 配两个 `VITE_` 环境变量。
Netlify：`netlify.toml` 已含 build/publish 配置，同样只配两个环境变量。
GitHub Pages：`npm run build` 后把 `dist/index.html` 传到仓库根目录（本项目当前就是这样上线的）。

Supabase → Authentication → URL Configuration 里把正式域名加进 Site URL / Redirect URLs；想跳过邮箱确认就开 `Confirm email = off`。

## 6. 双设备验收

1. 设备 A 注册 → 生成专属码；设备 B 注册 → 输入专属码、选关系与身份 → A 确认绑定
2. A 提交报备（可加图片 / 语音）→ B 不刷新看到待审批与未读红点 → B 驳回并写理由
3. A 看到驳回 → 发起申诉 → B 同意 / 拒绝并回复 → 双方消息中心出现通知
4. A 在我的主页改头像昵称 → B 端 Realtime 后刷新可见；两台设备刷新 / 换浏览器数据一致
5. 未绑定账号（设备 C）看不到 A、B 的报备，也拿不到报备媒体
6. 花费申请：填金额（两位小数）→ 审批 / 驳回 / 申诉全流程；主页统计总额
7. 社区：A 发文字 + 图片 + 语音 → B 不刷新看到；B 评论 → A 实时收到评论与通知；A 回复 B 的评论显示「回复 @昵称」；含敏感词的正文显示 `xxx`
8. 签到 / 打卡 / 商店 / 背包：签到加金币经验、重复签到不加；双方打卡后天数 +1；兑换扣金币入背包；补签卡只能补过去 7 天未签到日期
9. 手机宽度（390px）打开：底栏只有一行 5 个入口，「我的」不换行、不溢出，页面最后一项可滚动到导航上方
10. 极速报备：`#/new?mode=quick` 只填时间 + 内容即可提交，进入待审批；详情页「补充信息」补地点 / 图片 / 语音后时间线出现记录
11. 外观主题：我的 → 外观主题切到「液态玻璃」，卡片 / 底栏 / 弹窗立即变玻璃质感，刷新与换设备后仍保持
12. 社区空状态：清空测试数据后显示「还没有动态，来发布第一条吧」，新发内容与评论仍实时同步、敏感词显示 `xxx`
13. 邮件：A 提交报备后，B 的注册邮箱收到「新审批提醒」；B 驳回后 A 收到结果邮件；A 关闭「审批结果邮件」后再驳回只留站内通知
14. 切换账号 / 退出当前 / 退出全部：切换后数据隔离，退出后回到干净登录页

## 7. 安全说明

- 前端没有 service_role key；所有越权写操作在 Postgres 里被 RLS 或 RPC 拒绝
- 社区原文 `content` 列对普通用户不可读（只授过滤后的 `filtered_content` 与安全视图），直接 `select content` 返回权限错误
- 邮件正文只有摘要 + 站内链接，点开仍需登录并有权限才能看详情
- 敏感词由服务端 `filter_sensitive_text()` 统一处理（大小写、全半角、分隔符、重复字符变体），前端只展示过滤结果