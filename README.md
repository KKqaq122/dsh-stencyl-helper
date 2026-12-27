# Stencyl 积木助手

> 将自然语言需求转换为 Stencyl 4.2.0 中可手动照拖的积木搭建说明。

`dsh-stencyl-helper` 是一个 DSH（DeepSeek Harness）模式插件包。安装后会在 DSH 中新增 **「Stencyl 积木助手」** 模式（模式 ID：`stencyl`）。

## 功能

- 把自然语言功能需求转换成可在 Stencyl 4.2.0 编辑器中手动照拖的积木搭建说明，输出包含前置准备、事件挂载位置、编号积木清单和自检清单。
- 只使用知识库中收录的积木原始英文名和 tag；不改写英文名，不发明知识库中不存在的积木，不输出 Haxe 代码。
- 缺少必要积木，或缺少 Actor、碰撞组、Game Attribute、动画名等前置条件时，先列出“缺少的积木/前置条件”，不编造可运行步骤。
- 需求涉及的积木未被知识库收录时，明确标注“知识库未收录”。
- 模式只开放只读文件工具（`read` / `grep` / `glob`），不写入或修改工作区文件。

## 知识库

包内 `kb/` 附带两份对应的知识库，共收录 **697 个积木**：

- 阅读版：[`./kb/Stencyl积木知识库.md`](<./kb/Stencyl积木知识库.md>)
- 机器可读版：[`./kb/stencyl-knowledge-base.json`](<./kb/stencyl-knowledge-base.json>)

知识库包含积木原始英文名称/tag、参数槽（`#order` 类型）、下拉选项（英文（中文）(code)）和 Actor 目标槽规则。`cordis.patch.yml` 中使用相对于插件包根目录的路径引用这两份文件。

### Actor 目标槽规则

知识库共标记 **134 个积木 / 135 个 Actor 目标槽**（`<actor .../>` 字段）。模式会严格按以下规则解释：

- `self`：当前行为自己所属的 Actor，XML 中写作 `<ACTOR eid="this"/>`。
- `last created actor`：临时引用，仅在创建该 Actor 之后、同一个代码块内有效；离开该代码块后不能假定它仍指向同一个 Actor。
- `last collided actor`：临时引用，仅在碰撞事件内有效（例如 `collision` / `event-collide-*` 事件）；离开该碰撞事件后不能继续依赖它。
- 跨事件 / 跨代码块 / 跨行为：必须先把该 Actor 存入 Actor Attribute，之后通过该属性读取。
- 多 Actor 槽（如 `event-collide-actortoactor` 的 `#0`、`#1`）：按槽位 `#order` 分别对应，不要只当“第一个参数”。

## 安装

需要支持 `dsh.bundle` 的 DSH 版本。使用本地目录安装（在包含 `stencyl-helper-publish` 的上级目录执行，将 `<profile>` 替换为实际 profile 名称，例如 `desktop` 或 `web`）：

```sh
dsh plugin --profile <profile> add ./stencyl-helper-publish
```

发布到 npm 后可直接按包名安装：

```sh
dsh plugin --profile <profile> add dsh-stencyl-helper
```

也可以安装 tarball：

```sh
dsh plugin --profile <profile> add ./dsh-stencyl-helper-0.1.0.tgz
```

也可以通过 DSH 的插件管理界面添加本地插件目录。安装后选择 **「Stencyl 积木助手」** 模式（`stencyl`）新建会话即可使用；如果界面尚未出现新模式，请重启 DSH。

## 包结构

```text
stencyl-helper-publish/
├── package.json
├── cordis.patch.yml
├── README.md
├── LICENSE
└── kb/
    ├── Stencyl积木知识库.md
    └── stencyl-knowledge-base.json
```

本包不包含额外的 npm 依赖或构建步骤，复用 DSH 内置的 `@deepseek-ai/dsh-agent-preset`、`@deepseek-ai/dsh-persona`、`@deepseek-ai/dsh-tool-fs` 和 `@deepseek-ai/dsh-tool-fs-search`。

## 许可

[MIT](./LICENSE) © 2026 KKqaq122
