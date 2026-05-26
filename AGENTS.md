# 项目说明：哪吒互动网页小游戏

## 项目概览

这是一个单文件 HTML/CSS/JavaScript 网页小游戏，主题是 Q 版哪吒的概率分身闯关。当前页面主标题是：

`我命由我，不由概率`

游戏核心创意：玩家不是直接控制哪吒行动，而是点击一句咒语，让系统根据概率分支随机召唤不同状态的哪吒分身。这个设计借用了“输入提示词后生成不同结果”的感觉，用游戏方式表现概率、随机性和惊喜。

## 目录结构

```text
.
├── AGENTS.md
├── index.html
├── images/
│   ├── nezha-normal.png
│   ├── nezha-fire.png
│   ├── nezha-wheel.png
│   ├── nezha-ribbon.png
│   └── nezha-angry.png
├── server.log
└── server.err.log
```

说明：

- `index.html`：完整网页游戏，包含 HTML、CSS、原生 JavaScript。
- `images/`：5 张哪吒状态图，均为透明背景 PNG。
- `server.log` 和 `server.err.log`：本地预览服务产生的临时日志，目前为空，不建议提交。
- `AGENTS.md`：给后续开发者或 AI 助手看的项目记忆文件。

## 运行方式

这是静态网页，可以直接打开：

[index.html](D:/cursor/codex/nezha-animati/index.html)

也可以用本地静态服务预览。当前曾使用过的预览地址是：

[http://127.0.0.1:8010/index.html](http://127.0.0.1:8010/index.html)

启动本地服务示例：

```powershell
cd D:\cursor\codex\nezha-animati
python -m http.server 8010 --bind 127.0.0.1
```

## 当前主要功能

- 60 秒倒计时挑战。
- 当前分数显示。
- 算力条与算力说明。
- 三个咒语按钮：
  - `火尖枪，冲！`
  - `混天绫，缠！`
  - `风火轮，跑！`
- 点击咒语后显示概率分支动画。
- 随机选中一个分支并高亮。
- 中央哪吒根据结果切换状态图和动画。
- 结果提示文字显示本次分身、效果和得分。
- 连续三次抽到普通哪吒会弹出搞笑提示。
- 连续快速点击 5 次会触发“魔童觉醒模式”。
- 新增了“主人公数智雷达”面板，用雷达图和数据条表现分身状态变化。

## 玩法说明

玩家操作顺序：

1. 点击底部任意咒语按钮。
2. 观察右侧概率分支区，查看 4 条可能路径和对应概率。
3. 被选中的路径会发光。
4. 看中间舞台，哪吒会切换状态并播放动画。
5. 分数增加，数智雷达同步变化。

游戏目标：在 60 秒内尽量获得高分。

## 概率与分身逻辑

主要逻辑在 `index.html` 的 JavaScript 中：

- `spellSets`：定义三个咒语以及各自可能出现的分身结果。
- 每个结果包含：
  - `key`：对应角色状态。
  - `title`：显示名称。
  - `desc`：效果描述。
  - `score`：得分。
  - `weight`：概率权重。
  - `anim`：角色入场动画。
  - `fx`：附加特效。
- `pickOutcome()`：根据权重随机选中一个结果。
- `applyOutcome()`：切换角色图片、播放动画、加分、更新提示和雷达。

## 算力条设定

算力条不是单纯装饰，它有游戏内解释：

- 每次念咒会消耗一点算力。
- 算力用于推演 `9999` 种可能性。
- 算力会自动恢复，表示哪吒边闯关边重新蓄力，所以不会彻底用完。
- 魔童觉醒时，算力条会变成“混沌能量条”。

相关函数：

- `consumeEnergy()`
- `updateEnergy()`
- `triggerChaos()`

## 魔童觉醒模式

触发方式：连续快速点击按钮 5 次。

效果：

- 页面进入红色觉醒氛围。
- 算力条文案变成“混沌能量条”。
- 稀有分身概率提高。
- 得分倍率提高。
- 持续 8 秒。
- 页面显示文案：`我命由我，不由概率！`

## 数智雷达面板

合并进来的新功能是“主人公数智雷达”。它展示 6 项指标：

- 灵识
- 战意
- 速度
- 控火
- 法器
- 稳定

相关逻辑：

- `metricLabels`
- `metricProfiles`
- `updateMetricPanel()`
- `buildMetrics()`
- `metricsToPoints()`

雷达会根据当前分身类型、得分、算力和是否觉醒来变化。

## 图片资源

当前角色资源包括：

- `images/nezha-normal.png`：普通哪吒
- `images/nezha-fire.png`：火焰哪吒
- `images/nezha-wheel.png`：风火轮哪吒
- `images/nezha-ribbon.png`：混天绫哪吒
- `images/nezha-angry.png`：生气爆发哪吒

这些图是统一 Q 版 3D 卡通风格，参考用户提供的哪吒图片生成，并已处理为透明背景。

## 视觉风格

整体风格：

- 中国神话
- Q 版 3D
- 游戏界面
- 红色、金色、黑色、火焰橙为主

页面包含：

- 火焰与红绫背景氛围。
- 符咒风格按钮。
- 概率分支卡片。
- 中央角色舞台。
- 数智雷达面板。

## Git 状态记忆

当前历史中可见的提交：

```text
060f8cf Restore Nezha destiny title
15aaae3 Add Nezha stat radar panel
70a907b Initial Nezha probability game
```

当前本地 `main` 曾显示比 `origin/main` ahead 2，说明本地有两个提交尚未推送到远程。

远程仓库：

[https://github.com/BMIHuangchen/nezha-animation.git](https://github.com/BMIHuangchen/nezha-animation.git)

## 提交注意事项

提交前建议先检查：

```powershell
git status
```

不要直接无脑提交本地日志文件。建议只添加需要的文件：

```powershell
git add index.html AGENTS.md
git commit -m "Update project documentation"
```

`server.log` 和 `server.err.log` 是本地运行服务产生的临时文件，不建议提交。后续可以添加 `.gitignore` 忽略：

```text
server.log
server.err.log
```

## 开发注意事项

- 当前项目没有构建系统，没有依赖安装步骤。
- 主要开发入口是 `index.html`。
- 修改文字时注意文件编码保持 UTF-8。
- PowerShell 直接 `Get-Content` 有时会显示中文乱码，但文件本身可能仍是 UTF-8。判断时可用浏览器或支持 UTF-8 的工具确认。
- 每次前端改动后，建议刷新预览地址确认效果。
- 给用户最终回复时，记得附上可点击预览链接。
