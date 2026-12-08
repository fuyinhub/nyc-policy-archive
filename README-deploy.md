# 纽约华人商家政策速递存档站 — Amplify 部署说明

> 纽约版，每周四更新。照搬 DFW 版（policy.runtlyaiflow.com）的做法：纯静态站，没有自己的后端；留言和投票共用存链接工具的 2 号后端（表里加了 `city` 字段区分两个城市）。
> 下一期是纽约第 1 期，尚未发布。

## 仓库里有什么

| 文件 | 用途 |
|---|---|
| `index.html` | 存档站首页（由 `build.py` 从 `issues.json` 生成；目前 0 期） |
| `issues.json` | 每期的期数、日期、重点（新一期发布时先改这里，再跑 `build.py`） |
| `build.py` | 读 `issues.json` 生成 `index.html`（`python3 build.py`）。页头页脚的链接和介绍都写在这个模板里，直接改 `index.html` 会在下次生成时被覆盖 |
| `config.js` | 后端地址和 publishable key（已填好，和 DFW 共用 2 号后端），外加 `city: "nyc"` |
| `comments.js` | 匿名留言 + “这个有用”的前端逻辑（原生 JS，无依赖）；每次请求都带 `city=nyc` |
| `amplify.jsonc` | Amplify 应用配置：纯静态站，无后端；应用名 `nyc-policy-archive`；构建是无操作命令，输出目录 `.` |
| `wechat-qr.png` | Runtly 微信二维码（和 DFW 同一个，内容一致） |
| `.gitignore` | 拦住 `.secrets/`、`.amplify/`，机密不进仓库 |

**决定好的规则（2026-12-08）：** 留言匿名（不收集姓名/联系方式）、审核后显示；每期一个“这个有用”按钮带真实计数。计数只来自接口返回的真实行数，后端没接通时不显示假数字。发布只认 Joy 在 Space 发布指令框里提交的“发布纽约第 N 期，本期重点：……”，并二次确认。

## 第 0 步：新建仓库（Joy 在 GitHub 网页上做，2 分钟）

GitHub App 没有建仓库的权限，所以这一步须她本人做：打开 github.com/new，仓库名填 `nyc-policy-archive`，归属 `fuyinhub`，选 Public，不勾 README。建好后告诉 Muse，Muse 把本地这份网站包推上去。

## 第 1 步：把仓库加进 Amplify 的 GitHub 授权（Joy 在 GitHub 网页上做）

Amplify 的 GitHub App 现在只授权了 `link-vault` 和 `dfw-policy-archive` 两个仓库，不加新仓库，控制台里选不到它：GitHub → Settings → Applications → AWS Amplify → Configure → Repository access → 勾上 `nyc-policy-archive` → Save。

## 第 2 步：在 Amplify 控制台连接仓库建应用（手机上就能做）

1. 打开 AWS Amplify 控制台（已登录的账号），点 **Deploy an app**。
2. 选 GitHub，找到仓库 `fuyinhub/nyc-policy-archive`，分支选 `main`。
3. 构建设置按仓库里 `amplify.jsonc` 的来（已填好无操作命令、输出目录 `.`），不要改。
4. 点 **Save and deploy**，等一分钟左右，状态变成 Deployed。
5. 打开 Amplify 给的临时地址：首页能打开，就说明静态站好了。留言和投票要等第 3 步的域名和跨域放行都好了才可用（临时地址也要加进跨域名单，见第 3 步）。

## 第 3 步：域名改指到 Amplify（Cloudflare 后台，Joy 本人做）

1. 在 Amplify 控制台 → App settings → Custom domains，添加 `nyc.runtlyaiflow.com`。**选 Manually managed**（runtlyaiflow.com 的 DNS 留在 Cloudflare，不要选 Amplify managed，否则 DNS 会被搬去 Route 53）。
2. Amplify 会给出 3 条要填的记录：一条 CNAME（`nyc` 指到 Amplify 临时地址）、一条验证 CNAME、一条 TXT。照着填进 runtlyaiflow.com 那个 Cloudflare 账号（就是今天 policy 那个账号），代理全部关（DNS only）。
3. 告诉 Muse 临时地址是什么，Muse 把它加进留言转发接口的跨域放行名单（只放行 `https://nyc-policy-archive.amplify.app` 和 `https://nyc.runtlyaiflow.com` 两个来源）。
4. 等 DNS 生效后打开 https://nyc.runtlyaiflow.com 验证：首页能打开；留一条测试留言、点一次“这个有用”，都正常才算完。

## 审核留言怎么做

和 DFW 共用一个审核页：https://link-vault-ly7yya.amplify.app/admin.html（须用存链接工具账号登录）。页上有城市筛选（全部／DFW／纽约），待审核里通过／不通过／删除，已处理里也能删。

## 以后发新一期（流程和 DFW 一样，只是周四）

1. Space 里照常写稿、核对、发布确认（每周四 06:30 初稿，Claude 核对，中午 12:00 看门人检查）。
2. 把新 PDF 放进 `pdf/`（如 `issue-001.pdf`），在 `issues.json` 最前面加一期，跑 `python3 build.py` 重新生成 `index.html`。
3. 提交并推送到 GitHub，Amplify 自动重新部署。
4. 打开 https://nyc.runtlyaiflow.com 验证首页和 PDF。

## 费用

Amplify Basic 计划 $0/月、无时间限制：最多 25 个应用、2 个后端，超额度会暂停、不会扣费。这个存档站是其中 1 个应用；它用的后端属于 link-vault 应用（2 号共享后端），不单独占名额。
