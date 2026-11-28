# web-ui-craft

一套给 AI Agent 用的 web UI 技能包:从四个真实设计案例提炼出的视觉系统 —— 设计令牌、字体阶梯、13 个组件配方、4 个可运行模板、一份验收清单。

目标很具体:**让产出的界面像设计师做的,而不是默认组件堆叠。**
只做浅色界面——不提供深色主题,也不用深色卡片制造层级。

![监控台模板](assets/preview/console-light.png)

![浅色数据卡模板](assets/preview/widget-light.png)

## 里面有什么

| 路径 | 内容 |
|---|---|
| `SKILL.md` | 入口:定调 → 8 条硬规则 → 7 步流程 → 交付定义 |
| `references/design-language.md` | 令牌全表、字体阶梯、空间/圆角/阴影、动效表、十种"模板味"反例 |
| `references/recipes.md` | 13 个组件配方(单位网格 / 分段柱 / 点阵 / 覆盖率矩阵 / 拖拽 / 进度 flourish …),每个含可直接抄的 CSS/JS |
| `references/cases.md` | 四个案例的结构拆解:学什么、别照抄什么、怎么混搭 |
| `references/review.md` | 验收清单 A–G:视觉 / 无障碍 / 响应式 / 状态 / 数据诚实 / 技术 / 截图 |
| `assets/tokens.css` | 浅色令牌(纸白 / 纯白)+ card / btn / pill / field 基础件 |
| `templates/*.html` | 四个单文件、无依赖、可直接改的页面 |
| `assets/preview/*.png` | 四个模板的成品截图(验收基准) |

## 安装

```sh
git clone https://github.com/lxf-lxf/web-ui-craft.git
cp -R web-ui-craft ~/.agents/skills/web-ui-craft
```

DeepSeek Harness 会扫描 `~/.agents/skills`(用户级)和 `<项目>/.agents/skills`(项目级);其它 agent 工具放进各自的 skills 目录即可。目录名保持 `web-ui-craft`,与 frontmatter 里的 `name` 一致。

## 怎么用

在会话里直接描述需求就行:

> 用 web-ui-craft 做一个 API 网关监控页,重点看 QPS 和 5xx
>
> 把这个页面改得高级一点(附文件)

技能会先定调(表面 / 底色 / 焦点 / 密度 / 情绪),从最接近的模板起步,按配方实现签名图形,最后按 `references/review.md` 逐条验收。

## 四个模板

| 模板 | 用途 | 预览 |
|---|---|---|
| `widget-light.html` | 资源用量 / 配额 / 存储 / 账单 | [看](assets/preview/widget-light.png) |
| `console-light.html` | 监控 / 告警 / 日志 / 安全 | [看](assets/preview/console-light.png) |
| `agent-progress-light.html` | Agent 运行 / 批量任务 / 长流程 | [看](assets/preview/agent-progress-light.png) |
| `delegate-light.html` | 任务分派 / 看板 / 队列(含真实拖拽) | [看](assets/preview/delegate-light.png) |

四个模板都是单文件 HTML,内联 CSS/JS,**无 CDN、无外部字体**,双击即可打开;1440 与 390 两个宽度验过。

## 八条硬规则(摘要)

1. 一个强调色 + 一条中性阶(纸白 `#EFEDEA` 或纯白 `#FFFFFF`);分类色 ≤ 6 且只用于数据。
2. 发丝线分带,不要盒子里套盒子。
3. 数字是主角:等宽 + `tabular-nums`,单位小一号退灰。
4. 4px 网格;卡片内边距 20–24。
5. 每张主卡给一句"设计者的话"(比例口径 / 更新时间 / 阈值)。
6. 动效只做 transform / opacity,120–240ms;一屏一个 flourish,尊重 `prefers-reduced-motion`。
7. 状态齐全:空、加载、错误、忙碌、成功、悬停、禁用。
8. 真内容:数字自洽(图例相加等于总数、网格格数整除容量)。

## 说明

- `references/cases.md` 记录的四个参考案例来自小红书设计师作品;截图因版权原因未包含在仓库内,拆解文字已足够复现结构。
- 当前仓库未附许可证(默认保留所有权利)。需要 MIT 之类的话,开个 issue 或在 fork 里自行添加。
