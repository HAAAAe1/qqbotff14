# AGENTS.md

给接手这个仓库的 AI / 开发者的说明书。读完这份，你应该能直接写出一个能跑的 TRSS-Yunzai 插件，而不是写出一个「看起来对、装上去报错」的插件。

先读 `README.md`（面向使用者的安装/配置/命令表），这份只讲**怎么写代码**。

**新来的 agent 按这个顺序走**：

1. 别急着写。先看 `plugins/` 里最接近需求的那个文件，照抄结构（§11 有「什么需求抄哪个」对照表）。
2. 定三件事：文件放哪（§1）、`priority` 填多少（§3）、命令前缀会不会被别的插件吃掉（§3）。
3. 写完过一遍 §12 检查清单，再动手装。

---

## 0. 这个仓库是什么

- **运行框架**：TRSS-Yunzai **3.1.3**，Node **22**，ESM（`import` / 顶层 `await` 可用）。
- **部署形态**：个人 QQ 号 + 协议端（SnowLuma / OneBot v11），**不是官方 Bot API**。所以没有审核、没有模板消息，`e.reply` 就是发一条普通聊天消息。
- **目标环境**：国服（CN）。所有区服名、活动名、接口都按国服实测。
- **仓库性质**：**归档库，不是可加载的插件目录**。`plugins/<功能>/xxx.js` 的分层只是为了好找，插件文件里的相对路径是按「平铺」写的。

## 1. 安装方式（决定了你代码里怎么写路径）

插件必须**平铺**到 `TRSS-Yunzai/plugins/example/` 下：

```bash
cp plugins/market/market.js /path/to/TRSS-Yunzai/plugins/example/
```

原因：每个插件第一行都是

```js
import plugin from '../../lib/plugins/plugin.js'
```

这个相对路径是从**文件所在目录**算的。文件在 `TRSS-Yunzai/plugins/example/market.js` 时，`../..` 正好是 `TRSS-Yunzai/`，所以能解析到 `lib/plugins/plugin.js`。一旦多套一层（`plugins/example/ff14/market.js`），`../..` 就变成 `plugins/`，直接 `ERR_MODULE_NOT_FOUND`。

**不要为了「整齐」去改这个相对路径。** 它是整个生态的硬约定。

配套数据目录同理：平铺后，插件旁边的 `data/` 就是 `TRSS-Yunzai/plugins/example/data/`。

## 2. 最小可运行骨架

```js
import plugin from '../../lib/plugins/plugin.js'
import fs from 'node:fs'
import path from 'node:path'
import { fileURLToPath } from 'node:url'

const __dirname = path.dirname(fileURLToPath(import.meta.url))
const DATA = path.join(__dirname, 'data', 'my-plugin.json')

export class MyPlugin extends plugin {
  constructor () {
    super({
      name: '我的插件',
      dsc: '一句话说明',
      event: 'message',
      priority: 3000,
      rule: [
        { reg: '^#我的命令\\s*(.*)$', fnc: 'run' },
        { reg: '^#清空我的数据$', fnc: 'clear', permission: 'master' }
      ]
    })
  }

  async run (e) {
    const kw = (e.msg.match(/^#我的命令\s*(.*)$/) || [])[1]?.trim()
    if (!kw) return e.reply('用法：#我的命令 关键词')
    return e.reply(`收到：${kw}`)
  }
}
```

几点：

- 类名随意，但必须 `extends plugin` 且 `export`。loader 会遍历模块的**所有导出**，凡是带 `prototype` 的都当插件类加载 ⇒ 一个文件放多个插件类也不会报错（现有插件都是「一个文件一个类」）。
- `super({...})` 里的 `rule` 数组是唯一的命令来源，没有别的注册方式。
- `fnc` 是**方法名字符串**，不是函数引用（跟 miao-plugin 不同）。
- 可选 `init()`：返回 `"return"` 可以让这个插件被跳过加载（用于缺配置时静默禁用）。
- 写文件统一 `fs.writeFileSync(tmp)` 再 `fs.renameSync(tmp, final)`，避免半截 JSON。

## 3. 消息分发规则（最容易踩的地方）

`lib/plugins/loader.js:300-330` 的真实逻辑：

```
按 priority 升序遍历所有插件的所有 rule
  ├─ event 不匹配 → 跳过
  ├─ reg 不匹配 e.msg → 跳过
  ├─ 权限不足 → 回「暂无权限」并 return（不会继续找别的插件）
  └─ 命中 → await fnc(e)
        ├─ 返回 false → continue（继续试下一条规则，可以跨插件）
        └─ 其他任何返回值（含 undefined）→ return，整条消息分发结束
```

推论：

1. **数字小的先跑**，`priority` 越小越优先。默认 5000。
2. **首个命中就吃掉整条消息**，后面的插件一律收不到。所以宽正则会吞命令：`#f` 那条 `^#(?:[fF]14|[fF])` 会把 `#fflogs` 一起吃掉。写新命令前先 `grep -rn "reg:" plugins/` 看有没有前缀重合的。
3. 想「我先看看，不处理就交给别人」，就 `return false`。
4. `accept(e)` 是另一个钩子（`loader.js:290`）：返回 `"return"` 才真正拦截整条消息；返回 `true` 只是跳出 accept 循环，**后续 rule 照样跑**。想做全局守卫必须用 `"return"`。

当前优先级占用（不要撞，撞了先确认谁该先）：

| priority | 插件 |
|---|---|
| 0 | fflogs |
| 1 | wiki、glamour、ff14-gua |
| 2 | sites |
| 100 | greet |
| 200 | voice-music |
| 300 | 进群退群通知 |
| 500 | pvp-schedule、emojimix、slot-machine |
| 1000 | bis、frontline-game |
| 1143 | GroupSummary |
| 3000 | house-subscribe、ff14-news |
| 5000 | rising-stones、help、context-recycle、主动复读 |
| 555500 | chatgpt-plugin（`^[^#]` 全捕获，兜底 AI 对话） |

**新插件的命令一律以 `#` 开头**，否则会被 chatgpt-plugin 的 AI 对话兜底吃掉（或者你得排在它前面，而它会跟你抢所有自然语言）。

## 4. 权限

`filtPermission`（`loader.js:351`）：

- `permission` 省略 = 所有人可用。
- `'master'` = 只有 bot 主人（`config/config/other.yaml` 的 `master` 表）。
- `'owner'` / `'admin'` = 群主 / 群管理员。
- `e.isMaster` 永远直接放行，不看 `permission`。

⚠️ **`owner` / `admin` 只在群聊里生效**，代码是 `if (e.isGroup) {...}`。私聊里写 `permission: 'admin'` 等于对所有人开放。私聊场景要限权，只能用 `'master'`，或者在方法里自己判 `e.isMaster`。

另外：权限不足时 loader 会**先回一句「暂无权限」再 return**，插件方法根本不会执行，别指望在里面做二次判断。

## 5. 数据与路径

三种写法，选一种并保持一致：

```js
// ① 跟着插件文件走（推荐，平铺后 = plugins/example/data/xxx.json）
const __dirname = path.dirname(fileURLToPath(import.meta.url))
const DATA = path.join(__dirname, 'data', 'xxx.json')

// ② 依赖运行目录（bot 必须从 TRSS-Yunzai 根启动，换目录就炸）
const DATA = path.join(process.cwd(), 'plugins/example/data/xxx.json')

// ③ 相对模块 URL（仅 ESM，等价于 ①）
new URL('./data/xxx.json', import.meta.url)
```

**新代码用 ①**。`cwd` 方案在 `pm2` / 服务化 / ConEmu 启动目录不对时会指到别处，现有 `market.js`、`fflogs.js`、`rising-stones.js` 是历史包袱，别学。

`__dirname` 在 ESM 里不存在，必须先

```js
const __dirname = path.dirname(fileURLToPath(import.meta.url))
```

`bis.js` / `sites.js` / `news.js` 都这么写，照抄。

数据文件**不入库**（见 `.gitignore`），clone 下来是空的。插件必须能在文件缺失时给出人话提示，不能 `JSON.parse` 崩掉：

```js
if (!fs.existsSync(DATA)) return e.reply('[xxx] 缺少数据文件 data/xxx.json，先执行 #xxx更新')
```

## 5.1 仓库里没有的数据文件（clone 下来必须自己生成）

| 文件 | 谁要 | 怎么来 |
|---|---|---|
| `plugins/example/data/market-items.json` | market | 发 `#市场更新 强制`（自动拉 Item.csv 重建，约 30 秒） |
| `plugins/example/data/bis-source.xlsx` | bis | 手动从金山文档导出 Excel 放进去，再发 `#更新bis`（派生 `bis-data.json` / `bis-state.json`） |
| `plugins/example/data/ff14-sites.json` | sites | 发 `#更新网站` 现抓 |
| `plugins/example/data/ff14-news.json` | news | 首次运行自动建（第一次只入库不推送） |
| `plugins/example/data/house-subscribe.json` | house-subscribe | 首次订阅时自动建 |
| `plugins/example/fflogs.json` | fflogs | `cp plugins/fflogs/fflogs.example.json` 后填 clientId / clientSecret |
| `plugins/example/rising-stones.json` | rising-stones / glamour | 发 `#石之家绑定` 走登录 |
| `TRSS-Yunzai/ff14-signin/`（同级目录，不是 plugins 下） | rising-stones | 外部 Python 项目，负责刷 Cookie；没有它就只能手动贴 Cookie |

## 6. 热更新（改完要不要重启）

| 改什么 | 生效方式 |
|---|---|
| `plugins/example/*.js`（平铺插件） | chokidar 自动重载，**不用重启** |
| `plugins/example/data/*.json` | 每次读取即时生效（自己别做内存缓存就行） |
| 模块顶层的 `const cache = new Map()` 之类单例 | 必须重启，热重载只换 class 不重置模块作用域 |
| 带 `index.js` 的插件目录（如 earth-k） | 改 `apps/*.js` **不会**热重载，必须重启 |
| `utils/`、`apps/`（framework 层） | 必须重启 |

热重载日志长这样：`[修改插件][example][market]` / `[新增插件][market]`。看不到这行就是没被监听（文件放错目录了）。

## 7. 发消息

```js
e.reply('文本')                            // 回当前会话
e.reply('文本', true)                      // 引用回复（带上原消息）
e.reply('文本', false, { at: true })       // 群聊里 @ 发送者
e.reply('文本', false, { recallMsg: 30 })  // 30 秒后自动撤回（连原消息一起）
e.reply(segment.image(bufferOrPath))       // 图片
e.reply(['文本', segment.image(p)])        // 混合
this.reply(...)                            // 等价（plugin 基类代理到 e.reply）

// 主动发（定时推送、订阅）
Bot.pickGroup(Number(groupId)).sendMsg('文本')
Bot.pickUser(String(userId)).sendMsg('文本')

// 合并转发（一条气泡里放多段）
await e.group.sendForwardMsg(nodes)  // nodes: [ { message: '文本' }, { message: seg } ]
```

⚠️ `e.reply` **默认不 @ 人**，要 `{ at: true }` 才会 `segment.at(e.user_id)`（`loader.js:470`）。想「回谁就 @ 谁」得自己传。

- `plugin`、`segment`、`logger`、`Bot` 都是 Yunzai 注入的**全局变量**，不要 import（import 会报找不到模块）。`app.js:30` 挂 `global.Bot`，`loader.js:14-15` 挂 `global.plugin` / `global.segment`，`log.js:90` 挂 `global.logger`。
- 需要跨重启的共享状态可以用 `global.redis`（Yunzai 自带，配置在 `config/config/redis.yaml`）；但本仓库所有插件一律用本地 JSON，没引入 Redis 依赖，保持这个风格。
- **合并转发在部分协议端会失败**，必须准备纯文本回退（`news.js`、`help.js` 都做了）。
- 群聊 `e.group` 有值，私聊为 `undefined`；用 `e.isPrivate` 判断，不要判 `e.group_id`。
- 长文本自己截断，QQ 单条有长度上限；正文类回复建议 `slice(0, 1500)`。
- **不要 `console.log`**，用全局 `logger`（`logger.mark/info/warn/error`）。`console.log` 不进 `logs/command.*.log`，排查时等于没写。

## 8. 定时任务

用基类的 `task`，不要在构造函数里裸 `setInterval`（进程重启就没了，且不跟随热重载）：

```js
this.task = [{
  name: '每周自检',
  cron: '10 */2 * * *',       // 每 2 小时的第 10 分钟
  fnc: () => this.someMethod()
}]
```

需要「启动后延时 N 分钟跑一次」这种，才用 `setTimeout` + `setInterval`（`market.js:343`、`bis.js:179` 是这种），并且要存下 timer 句柄，热重载时清掉，否则重载几次会跑几份。

## 9. 外部接口事实（都是实测过的，别再重新试错）

| 服务 | 端点 | 关键事实 |
|---|---|---|
| Universalis | `https://universalis.app/api/v2/{world\|中国}/{itemIds}?listings=N&entries=N` | 只认数字 itemID，**没有名字搜索接口**（`/search`、`/items` 全 404）。`minPrice` 混 HQ/NQ，必须用 `minPriceNQ` / `minPriceHQ`。跨服只能同大区。 |
| 灰机 wiki | `https://ff14.huijiwiki.com/index.php?title=Special:Search&search=<kw>` + `/wiki/<标题>` | **裸 HTTP 直连一律 403**（`api.php` 和页面都 403，2026-11-26 复测），必须 puppeteer 带真实浏览器。`Special:Search` 命中率很低，正常；没结果时靠 `tryDirect()` 逐命名空间（物品/道具/坐骑/NPC/任务/副本）直连抓正文。该站只放行家庭宽带 IP，机房 IP 必挂。 |
| 房屋 | `https://house.ffxiv.cyou/api/sales?server=<中文服名>` | 无需鉴权，返回在售列表。 |
| 国服公告 | `https://cqnews.web.sdo.com/api/news/newsList?gameCode=ff&CategoryCode=...&pageIndex=0&pageSize=50` | 裸请求可通，无需 cookie/UA。返回**不按时间排序**，要自己按 `PublishDate` 重排；`Summary === '333'` 是官网占位条目要跳过；去重只能用 `Id` 差集。 |
| 石之家 | `https://apiff14risingstones.web.sdo.com/api/home/...`（签到 `sign/signIn`、幻化 `glamour/randomGlamours`） | 需要登录 Cookie（`tempsuid`），Cookie 用 Playwright 刷，凭据只落本地 `data/`，**绝不入库**。 |
| FFLogs | `https://www.fflogs.com/api/v2/client` (GraphQL) | OAuth2 `client_credentials`，token 一年。服务器名用中文。同一个绝本在多个 zone 里各有一份 encounter，只查当前 zone 永远 0 条（历史映射见 README）。 |
| 物品索引 | GitHub `thewakingsands/ffxiv-datamining-cn` 的 `Item.csv` | 19MB，jsdelivr 镜像 600KB/s，`raw.githubusercontent` 只有 12KB/s，只能兜底。 |

通用要求：

- 一律 `AbortSignal.timeout(ms)`，别裸 fetch 无限等。
- 自己加内存缓存 + TTL，别每条消息都打一次外部接口。
- 外部接口失败要给**人话错误**（「接口挂了，稍后再试」），不要把 stack 直接丢给用户。

## 10. 依赖

装在 **Yunzai 根目录**，不是插件目录（`node_modules` 是共享的）：

```bash
cd /path/to/TRSS-Yunzai && pnpm add puppeteer xlsx
```

| 依赖 | 谁用 | 备注 |
|---|---|---|
| `puppeteer` | wiki、fflogs | 不用 `puppeteer` 自带的 Chromium，用系统 Edge/Chrome（`executablePath` 写死路径，见 `wiki.js` 顶部 `BROWSER_PATH`） |
| `xlsx` | bis | 解析本地 xlsx |
| `playwright` | rising-stones | 只用于刷 Cookie |

其余插件只用 Node 原生 `fetch` / `fs`。**新增依赖前先想清楚能不能用原生 fetch 解决**，这个仓库的原则是能不加就不加。

## 11. 参考实现（写新插件时抄哪个）

| 需求 | 抄这个文件 | 能学到什么 |
|---|---|---|
| 最简命令 + 参数解析 | `plugins/pvp/pvp-schedule.js`（93 行） | 纯本地计算、零依赖、无网络 |
| 外部 API + 缓存 + 限流 | `plugins/market/market.js` | 并发控制、90s 缓存、15s 用户冷却、索引自更新、缺文件兜底 |
| 本地文件存储 + 订阅列表 | `plugins/house-subscribe/house-subscribe.js` | 群/私聊统一 key、禁订阅名单、原子写 |
| 定时推送 + 合并转发回退 | `plugins/news/ff14-news.js` | task cron、seen 去重、转发失败回退文本 |
| 浏览器抓取 | `plugins/wiki/ff14wiki.js` | 自己拉 Edge + `--remote-debugging-port` + `puppeteer.connect`，失败重置连接 |
| 图片输出 | `plugins/fflogs/fflogs.js` | puppeteer 渲染 HTML → 截图 → `segment.image` |
| 模糊检索 + 本地索引 | `plugins/sites/sites.js` | 打分排序、同义词扩展、阈值过滤 |

## 12. 写新插件检查清单

- [ ] 文件平铺在 `plugins/example/<name>.js`，`import plugin from '../../lib/plugins/plugin.js'`
- [ ] `priority` 选一个没被占的号，且确认没有更早的插件用宽正则吃掉你的命令
- [ ] 命令以 `#` 开头
- [ ] 每个 `reg` 都有对应的 `fnc` 方法，方法名拼写一致
- [ ] 缺参数时回用法，不抛异常
- [ ] 网络请求有超时、有缓存、有失败文案
- [ ] 数据文件缺失时不崩，给操作指引
- [ ] 写文件用 tmp + rename
- [ ] 用 `logger`，不用 `console.log`
- [ ] 凭据读环境变量或本地 `data/*.json`，**不硬编码、不入库**
- [ ] 私聊/群聊都测过（`e.isPrivate`）
- [ ] 敏感操作加了 `permission: 'master'`

## 13. 硬禁区

1. 不改 `../../lib/plugins/plugin.js` 这个相对路径。
2. 不把 `plugins/<功能>/` 的分层结构直接塞进 `plugins/`（会导致模块找不到）。
3. 不在模块顶层做网络请求 / 读大文件（会阻塞整个 bot 启动）。
4. 不把 API key、Cookie、QQ 号写进代码提交。
5. 不用 `process.cwd()` 拼数据路径（历史包袱，不要扩散）。
6. 不改 `chatgpt-plugin` 的 `^[^#]` 兜底规则来给新插件让路 —— 会让所有自然语言消息被你的插件吃掉。
7. 动 earth-k 这类带 `index.js` 的插件目录前先确认：改完必须重启，别以为热重载生效了。
