# Changelog

## 0.1.2 — 2026-12-02

维护版，规则 34 → 35。24h 精确 `isError` 统计（5 会话 / 6,338 次调用 / 132 次错误，2.08%）里发现 `web fetch failed: TypeError: fetch failed` **4 次 / 2 会话**；旧匹配会把它判成「首次启动崩溃」，修复方向是错的。

- 新增 `web-fetch-failed`：web_fetch/fetch 拿不到网页时，先查 DNS 是否被 hosts 指到 127.0.0.1；GitHub 域名改用 gh-api.mjs（公共 DNS + 固定 IP）或 ego_http；不要先改 hosts。
- 本机实测：`gh-api.mjs` 与 `ego_http` 均可绕过 hosts；`diagnose("Error: web fetch failed: TypeError: fetch failed")` 现在命中新规则（confidence 99），不再误判为启动崩溃。

验证：`node --test` 5/5；smoke 35 条规则 / 36 段真实报错 / 5 段无关文本 / 工具形状全部通过；隔离 profile 启动无激活错误。已发布 tag `v0.1.2` + Release。

## 0.1.1 — 2026-11-21（晚）

维护版，规则 32 → 34，新增两条当天真实复现的错误：

- `image-extension-mismatch`：PNG/WebP 被存成 `.jpg` 时读图被拒（`the .jpg extension declares image/jpeg, but the bytes use a different image format`）。本机 24h 日志 7 次 / 2 会话；用「PNG 存成 .jpg」复现并验证改扩展名后可读。
- `edit-old-string-missing`：`old_string was not found`（读到旧版本 / 空白不一致 / 片段不唯一）。本机复现；24h 日志 5 次。

验证：`node --test` 5/5；smoke 5 组断言、35 段真实报错；隔离 profile 启动无激活错误。已发布 tag `v0.1.1` + Release。

## 0.1.0 — 2026-11-21

首个公开发布版。命名经过两次查重：内部代号 `dsh-why` 在 npm 已被另一件包占用；`dsh-firstaid` 在 npm 空闲但 GitHub 上已有同名急救类仓库，最终改用 `dsh-error-firstaid`（npm 与 GitHub 搜索均无占用）。

- 32 条规则：起动 / 安装 / 插件开发 / 运行 / 网络 / 使用 六个阶段
- 两个工具：`firstaid_error`（贴报错给解法）、`firstaid_list`（列出覆盖范围）
- 匹配不到明确返回"不猜"，并给出该带什么信息去问
- 每条规则标注来源：实测 22 条、社区报告 10 条
- 新增 6 条来自 2026-11-21 全量会话错误统计的规则：
  - `fs-write-needs-read`（先读后写策略拒绝盲写）
  - `fs-stale-after-change`（读到之后文件被改/被移走）
  - `plugin-invalid-output-oneof`（插件工具输出 schema 不匹配）
  - `shell-dialect-mismatch`（PowerShell 语法跑在 bash 里）
  - `claimcheck-check-title-missing`（claim_plan 的 check 缺 title）
  - `taskboard-version-conflict`（任务卡乐观锁冲突）
- 验证：`node --test` 4/4 pass；`node test/smoke.mjs` 5 组断言、33 段真实报错；隔离 profile 真实启动无激活错误
- 新增 locale（en/zh）、icon、SECURITY.md

## 0.0.x — 2026-11-17

内部迭代（未发布）：22 条规则 → 26 条规则；烟测 23 → 27 段真实报错。
