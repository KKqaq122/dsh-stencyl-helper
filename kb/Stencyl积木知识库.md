# Stencyl 积木知识库

> 生成时间：2026-12-27T10:45:50+08:00 ｜ 数据版本：`stencyl-block-knowledge-base` v1.0.0 ｜ 生成脚本：`build_stencyl_kb.py`

本文由工作区 `stencyl/Stencyl knowledge/` 下的 XML 与语言文件离线解析生成；同目录的 [`stencyl-knowledge-base.json`](stencyl-knowledge-base.json) 是完整机器可读版本，Markdown 是便于阅读的查阅版。

- 源 XML：`blocks.xml`（697 积木）、`events.xml`（事件定义）、`palette.xml`（积木面板分类）。
- 源语言：`en/`（behavior-blockhelp / behavior-blocks / behavior-events）与 `zh_CN/`（behavior-blocks；behavior-blockhelp 仅有注释），均位于 `Stencyl knowledge` 根下。
- 文本清洗：Markdown 显示文本会去掉 `[sp]`、`[sp:N]`、`[i:...]`、`[e:...]`、`[custom-button]` 等排版标记，并把 `%n [pct]` 写成 `%n%`；JSON 同时保留 `enRaw/zhRaw`。

## 0. 数据概览

- **积木**：697 个（event 52 / normal 329 / wrapper 27 / action 289）；已弃用 202；隐藏 23；无 `<fields>` 99；无参数槽 100。
- **Actor 目标槽**：134 个积木、135 个 `<actor>` 字段；39 个积木含 supplier 动态下拉。
- **下拉**：108 个顶层 `<dropdown>` 定义、334 个 `<c>` 选项（252 个唯一文本键）；静态引用 230 个，动态 supplier 引用 43 个。
- **Palette**：15 分类 / 50 分区 / 150 header / 405 block 条目（431 个 tag 位置、426 个唯一 tag）；271 个 `blocks.xml` 积木未静态出现在 palette（事件、隐藏积木、动态 blocklist 内容等）。
- **事件**：`events.xml` 有 42 个事件定义（11 分类 / 22 分区，其中 3 个空分区）；`blocks.xml` 有 52 个 `type=event` 积木，10 个未列入 `events.xml`。

## 1. Actor 目标槽规则

在本工作区的 `blocks.xml` 中，Actor 目标槽是字段元素 **`<actor .../>`**（小写，`grep` 时不要只搜大写的 `ACTOR`），共出现在 **134 个积木**的 **135 个字段**上。本文的“积木清单”以 `Actor 目标槽` 单独标记这类槽，并在槽位前保留 `#order`（`eid`/字段顺序）。

1. **`self` 对应 XML 中的 `<ACTOR eid="this"/>`。** 积木定义里的 `<actor>` 只是“这里要填一个 Actor 目标”的槽声明；在具体行为/事件的 XML 实例中，引用行为自己所属的 Actor 时写作 `<ACTOR eid="this"/>`。`blocks.xml` 本身不包含实例里的 `eid` 引用，提供的是槽定义。
2. **`last created actor`（最近创建的 Actor）是临时引用**：仅在创建该 Actor 之后、**同一个代码块内**有效。离开这个代码块后不能假定它仍指向同一个 Actor。
3. **`last collided actor`（最近碰撞的 Actor）是临时引用**：仅在**碰撞事件内**有效（例如 `collision` / `event-collide-*` 事件）；离开该碰撞事件后不能继续依赖它。
4. **跨事件必须存入 Actor Attribute**。需要让别的代码块、别的行为或后续事件继续访问某个 Actor 时，先把它写入 Actor Attribute（Actor 属性/变量），之后通过该属性读取，不要依赖 `last created actor`、`last collided actor` 这类临时引用。
5. **多 Actor 槽**：少数积木有多个 Actor 目标槽（例如 `event-collide-actortoactor` 有 `#0`、`#1` 两个 Actor 目标槽），应按槽位 `#order` 分别对应，不要只按“第一个参数”理解。

> 说明：上述 `last created actor` / `last collided actor` 的作用域与 `self` 的 XML 写法是 Stencyl 行为语义约定；源数据 `blocks.xml` 只给出 `<actor>` 参数槽，不直接记录这些运行期生命周期规则。

## 2. 积木清单

按 `blocks.xml` 的 `category` 分组，组内保持源文件顺序。**参数槽**列格式为 `#order 类型[详情]`；**下拉选项**列按 `<dropdown id>` 展开（`英文（中文） (code)`，多个用 `;` 分隔，多个下拉槽用 `<br>` 分隔）；`—` 表示无该内容或语言缺失。

### 2.1 events（52）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| init | when created | 每当创作时 | #0 代码块(code-block) | — | type=event |
| draw | when drawing | — | #0 代码块(code-block) | — | type=event |
| step | when updating | 每一个画面 | #0 代码块(code-block) | — | type=event |
| event-key-press-release | when %0 is %1 | — | #0 控件(control)；#1 下拉(dropdown)[pressedReleased]；#2 代码块(code-block) | pressedReleased: pressed (pressed); released (released) | type=event |
| event-key-any-press-release | when any key is %0 %2 %3 | — | #0 下拉(dropdown)[anyPressedReleased]；#1 代码块(code-block)；#2 附着积木(attached-block)[key-code]；#3 附着积木(attached-block)[key-char] | anyPressedReleased: pressed (Pressed); released (Released) | type=event |
| event-mouse-press-release | when the mouse is %0 | — | #0 下拉(dropdown)[pressedReleasedMovedDragged]；#1 代码块(code-block) | pressedReleasedMovedDragged: pressed (Pressed); released (Released); moved (Moved); dragged (Dragged) | type=event |
| event-mouse-enter-exit-actor | when the mouse %1 %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[mouseStates]；#2 代码块(code-block) | mouseStates: enters (1); exits (-1); is pressed on (3); is dragged on (4); is released on (5) | type=event；含 Actor 目标槽 ×1 |
| event-mouse-enter-exit-region | when the mouse %1 %0 | — | #0 区域(region)；#1 下拉(dropdown)[mouseStates]；#2 代码块(code-block) | mouseStates: enters (1); exits (-1); is pressed on (3); is dragged on (4); is released on (5) | type=event |
| event-gamepad-any-press-release | when any gamepad button is %0 %2 | — | #0 下拉(dropdown)[anyPressedReleased]；#1 代码块(code-block)；#2 附着积木(attached-block)[gamepad-input] | anyPressedReleased: pressed (Pressed); released (Released) | type=event |
| event-device-swipe | when the device is swiped %0 | — | #0 下拉(dropdown)[upDownLeftRight]；#1 代码块(code-block) | upDownLeftRight: up (Up); down (Down); left (Left); right (Right) | type=event |
| event-device-multitouch | when touch is %0 %2 | — | #0 下拉(dropdown)[multitouch]；#1 代码块(code-block)；#2 附着积木(attached-block)[mobile-multitouch] | multitouch: started (Started); dragged (Dragged); released (Ended) | type=event |
| event-focus-changed | when the game %0 focus | — | #0 下拉(dropdown)[focusState]；#1 代码块(code-block) | focusState: loses (code=""); gains (!) | type=event |
| event-delay | do after %0 seconds | 过 %0 秒之后做 | #0 数值(number)；#1 代码块(code-block) | — | type=event |
| event-periodic | do every %0 seconds | 每 %0 秒做 | #0 数值(number)；#1 代码块(code-block) | — | type=event |
| event-paused | when game is %0 | — | #0 下拉(dropdown)[pauseState]；#1 代码块(code-block) | pauseState: paused (code=""); unpaused (!) | type=event |
| event-actor-create-kill | when %1 is %0 | — | #0 下拉(dropdown)[actorCreateKill]；#1 Actor 目标槽；#2 代码块(code-block) | actorCreateKill: created (Created); killed (Killed) | type=event；含 Actor 目标槽 ×1 |
| event-type-create-kill | when a %1 is %0 %3 | — | #0 下拉(dropdown)[actorCreateKill]；#1 Actor 类型(actortype)；#2 代码块(code-block)；#3 附着积木(attached-block)[actor-created-killed] | actorCreateKill: created (Created); killed (Killed) | type=event |
| event-group-create-kill | when an actor of %1 is %0 %3 | — | #0 下拉(dropdown)[actorCreateKill]；#1 Actor 组(actorgroup)；#2 代码块(code-block)；#3 附着积木(attached-block)[actor-created-killed] | actorCreateKill: created (Created); killed (Killed) | type=event |
| event-actor-region | when %2 %0 %1 | — | #0 下拉(dropdown)[entersExits2]；#1 区域(region)；#2 Actor 目标槽；#3 代码块(code-block) | entersExits2: enters (Entered); exits (Exited) | type=event；含 Actor 目标槽 ×1 |
| event-type-region | when a %2 %0 %1 %4 | — | #0 下拉(dropdown)[entersExits2]；#1 区域(region)；#2 Actor 类型(actortype)；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] | entersExits2: enters (Entered); exits (Exited) | type=event |
| event-group-region | when an actor of %2 %0 %1 %4 | — | #0 下拉(dropdown)[entersExits2]；#1 区域(region)；#2 Actor 组(actorgroup)；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] | entersExits2: enters (Entered); exits (Exited) | type=event |
| event-actor-screen | when %0 %1 the %2 | — | #0 Actor 目标槽；#1 下拉(dropdown)[entersExits]；#2 下拉(dropdown)[sceneScreen]；#3 代码块(code-block) | entersExits: enters (entered); exits (exited)<br>sceneScreen: scene (Scene); screen (Screen) | type=event；含 Actor 目标槽 ×1 |
| event-type-screen | when a %0 %1 the %2 %4 | — | #0 Actor 类型(actortype)；#1 下拉(dropdown)[entersExits]；#2 下拉(dropdown)[sceneScreen]；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] | entersExits: enters (entered); exits (exited)<br>sceneScreen: scene (Scene); screen (Screen) | type=event |
| event-group-screen | when an actor of %0 %1 the %2 %4 | — | #0 Actor 组(actorgroup)；#1 下拉(dropdown)[entersExits]；#2 下拉(dropdown)[sceneScreen]；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] | entersExits: enters (entered); exits (exited)<br>sceneScreen: scene (Scene); screen (Screen) | type=event |
| collide | when this actor hits something else %1 %2 | 每当相撞时 | #0 代码块(code-block)；#1 附着积木(attached-block)[this-actor]；#2 附着积木(attached-block)[other-actor] | — | type=event |
| event-collide-actortoactor | when %0 hits %1 %3 %4 | — | #0 Actor 目标槽；#1 Actor 目标槽；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[second-actor] | — | type=event；含 Actor 目标槽 ×2 |
| event-collide-actortotype | when %0 hits a %1 %3 %4 | — | #0 Actor 目标槽；#1 Actor 类型(actortype)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[collide-actor-of-type] | — | type=event；含 Actor 目标槽 ×1 |
| event-collide-actortogroup | when %0 hits an actor of %1 %3 %4 | — | #0 Actor 目标槽；#1 Actor 组(actorgroup)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[collide-member-of-group] | — | type=event；含 Actor 目标槽 ×1 |
| event-collide-typetotype | when a %0 hits a %1 %3 %4 | — | #0 Actor 类型(actortype)；#1 Actor 类型(actortype)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[second-actor] | — | type=event |
| event-collide-grouptogroup | when an actor of %0 hits an actor of %1 %3 %4 | — | #0 Actor 组(actorgroup)；#1 Actor 组(actorgroup)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[second-actor] | — | type=event |
| event-sound-finished | when %0 finishes playing | — | #0 声音(sound)；#1 代码块(code-block) | — | type=event |
| event-channel-finished | when channel %0 finishes playing | — | #0 数值(number)；#1 代码块(code-block) | — | type=event |
| event-screen-fullscreen | when full-screen mode is entered or exited | — | #0 代码块(code-block) | — | type=event |
| event-screen-screensize | when screen size is updated | — | #0 代码块(code-block) | — | type=event |
| event-screen-gamescale | when game scale is updated | — | #0 代码块(code-block) | — | type=event |
| event-att-number | when %0 becomes %1 than %2 | — | #0 下拉(dropdown)[supplier:var:number]；#1 下拉(dropdown)[greaterLessThan]；#2 数值(number)；#3 代码块(code-block) | supplier:var:number（动态，选项由 var:number 决定）<br>greaterLessThan: greater (>); less (<) | type=event；含动态下拉(supplier) |
| event-att-equals | when %0 becomes %1 to %2 | — | #0 下拉(dropdown)[supplier:var:any]；#1 下拉(dropdown)[equalUnequal]；#2 下拉(dropdown)[supplier:var:any]；#3 代码块(code-block) | supplier:var:any（动态，选项由 var:any 决定）<br>equalUnequal: equal (code=""); not equal (!)<br>supplier:var:any（动态，选项由 var:any 决定） | type=event；含动态下拉(supplier) |
| event-att-bool | when %0 becomes %1 | — | #0 下拉(dropdown)[supplier:var:boolean]；#1 布尔(boolean)；#2 代码块(code-block) | supplier:var:boolean（动态，选项由 var:boolean 决定） | type=event；含动态下拉(supplier) |
| event-custom | when %0 happens | — | #0 代码(code)；#1 代码块(code-block) | — | type=event |
| event-custom-block | — | — | #0 代码块(code-block) | — | type=event |
| event-custom-block-global | — | — | #0 代码块(code-block) | — | type=event |
| event-custom-code | Arbitrary Code | — | #0 代码块(code-block) | — | type=event |
| event-custom-import | Import Statements | — | #0 代码块(code-block) | — | type=event |
| event-device-touch | when the device is %0 | — | #0 下拉(dropdown)[deviceStates]；#1 代码块(code-block) | deviceStates: touched (Pressed); dragged (Dragged); released (Released) | type=event；已弃用(deprecated) |
| event-device-touch-actor | when %0 is %1 | — | #0 Actor 目标槽；#1 下拉(dropdown)[deviceStates2]；#2 代码块(code-block) | deviceStates2: touched (0); dragged (1); released (2) | type=event；已弃用(deprecated)；含 Actor 目标槽 ×1；英文帮助缺失 |
| event-collide-actor | when this actor hits %0 %2 %3 | — | #0 Actor 目标槽；#1 代码块(code-block)；#2 附着积木(attached-block)[this-actor]；#3 附着积木(attached-block)[other-actor] | — | type=event；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| event-collide-type | when this actor hits a %0 %2 %3 | — | #0 Actor 类型(actortype)；#1 代码块(code-block)；#2 附着积木(attached-block)[this-actor]；#3 附着积木(attached-block)[collide-actor-of-type] | — | type=event；已弃用(deprecated) |
| event-collide-group | when this actor hits an actor of %0 %2 %3 | — | #0 Actor 组(actorgroup)；#1 代码块(code-block)；#2 附着积木(attached-block)[this-actor]；#3 附着积木(attached-block)[collide-member-of-group] | — | type=event；已弃用(deprecated) |
| custom-receive-message | — | — | #0 代码块(code-block) | — | type=event；已弃用(deprecated) |
| custom-receive-message2 | — | — | #0 代码块(code-block) | — | type=event；已弃用(deprecated) |
| receive-message | when %0 happens | — | #0 代码(code)；#1 代码块(code-block) | — | type=event；已弃用(deprecated) |
| receive-message-copy | when %0 happens | — | #0 代码(code)；#1 代码块(code-block) | — | type=event；已弃用(deprecated) |

### 2.2 input（30）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| key-code | key code | — | — | — | type=normal；隐藏(hidden) |
| key-char | character | — | — | — | type=normal；隐藏(hidden) |
| gamepad-input | input | — | — | — | type=normal；隐藏(hidden) |
| keystate | %1 %0 | — | #0 下拉(dropdown)[downPressRelease]；#1 控件(control) | downPressRelease: is down (Down); was pressed (Pressed); was released (Released) | type=normal |
| is-special-down | %0 is down | — | #0 下拉(dropdown)[shiftCtrl] | shiftCtrl: shift key (Shift); control key (Ctrl) | type=normal |
| simulate-key | simulate key %0 using %1 | — | #0 下拉(dropdown)[pressRelease]；#1 控件(control) | pressRelease: press (Press); release (Release) | type=action |
| keycode | key code of %0 | — | #0 下拉(dropdown)[key] | key: enter key (ENTER); backspace key (BACKSPACE); delete key (DELETE); shift key (SHIFT); control key (CONTROL) | type=normal |
| mousestate | mouse %0 | — | #0 下拉(dropdown)[downPressRelease] | downPressRelease: is down (Down); was pressed (Pressed); was released (Released) | type=normal |
| amousestate | mouse %1 %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[mouseActor] | mouseActor: is down on (Down); was pressed on (Pressed); was released on (Released); is over (Over) | type=normal；含 Actor 目标槽 ×1 |
| mousexy | %1 of %0 | — | #0 下拉(dropdown)[mouseLocations]；#1 下拉(dropdown)[xy] | mouseLocations: mouse (code=""); mouse press (Pressed); mouse release (Released)<br>xy: x (X); y (Y) | type=normal |
| mousedisp | %0 mouse cursor | — | #0 下拉(dropdown)[showHide] | showHide: hide (hide); show (show) | type=action |
| enable-gamepad | enable gamepad | — | — | — | type=action；已弃用(deprecated) |
| map-gamepad-control | map button %0 to control %1 | — | #0 文本(text)；#1 控件(control) | — | type=action |
| unmap-gamepad-button | unmap button %0 | — | #0 文本(text) | — | type=action |
| unmap-gamepad-control | unmap all buttons for control %0 | — | #0 控件(control) | — | type=action |
| set-gamepad-sensitivity | set analog sensitivity to %0% | — | #0 数值(number) | — | type=action |
| get-button-pressure | get pressure for control %0 | — | #0 控件(control) | — | type=normal |
| save-gamepad-config | save gamepad configuration to %0 | — | #0 文本(text) | — | type=action |
| load-gamepad-config | load gamepad configuration from %0 | — | #0 文本(text) | — | type=action |
| mousednew | mouse is %0 | — | #0 下拉(dropdown)[kupDown] | kupDown: down (code=""); up (!) | type=normal；已弃用(deprecated) |
| mousep | mouse %0 | 是否按下了鼠标? | #0 下拉(dropdown)[inputPress] | inputPress: was pressed (code=""); wasn't pressed (!) | type=normal；已弃用(deprecated) |
| mouser | mouse %0 | 是否释放了鼠标? | #0 下拉(dropdown)[inputRelease] | inputRelease: was released (code=""); wasn't released (!) | type=normal；已弃用(deprecated) |
| keydown2new | %1 is %0 | — | #0 下拉(dropdown)[kupDown]；#1 控件(control) | kupDown: down (code=""); up (!) | type=normal；已弃用(deprecated) |
| keypress2 | %1 %0 | — | #0 下拉(dropdown)[inputPress]；#1 控件(control) | inputPress: was pressed (code=""); wasn't pressed (!) | type=normal；已弃用(deprecated) |
| keyrelease2 | %1 %0 | — | #0 下拉(dropdown)[inputRelease]；#1 控件(control) | inputRelease: was released (code=""); wasn't released (!) | type=normal；已弃用(deprecated) |
| amoused | mouse %0 down on %1 | — | #0 下拉(dropdown)[is]；#1 Actor 目标槽 | is: is (true); isn't (false) | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| amouseo | mouse %0 %1 | — | #0 下拉(dropdown)[inputOver]；#1 Actor 目标槽 | inputOver: is over (code=""); isn't over (!) | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| amouseh | mouse %0 over %1 | — | #0 下拉(dropdown)[inputHover]；#1 Actor 目标槽 | inputHover: is hovering (code=""); isn't hovering (!) | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| amousep | mouse %0 on %1 | — | #0 下拉(dropdown)[inputPress]；#1 Actor 目标槽 | inputPress: was pressed (code=""); wasn't pressed (!) | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| amouser | mouse %0 on %1 | — | #0 下拉(dropdown)[inputRelease]；#1 Actor 目标槽 | inputRelease: was released (code=""); wasn't released (!) | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |

### 2.3 mobile（8）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| mobile-multitouch | %0 of touch | — | #0 下拉(dropdown)[multitouchPart] | multitouchPart: ID (touchPointID)); x (stageX - Engine.screenOffsetX) / (Engine.screenScaleX * Engine.SCALE)); y (stageY - Engine.screenOffsetY) / (Engine.screenScaleY * Engine.SCALE)) | type=normal；隐藏(hidden)；英文帮助缺失 |
| accelerometer | %0 of accelerometer | — | #0 下拉(dropdown)[xyz] | xyz: x (X); y (Y); z (Z) | type=normal |
| swipe-detect | swiped %0 | — | #0 下拉(dropdown)[upDownLeftRight] | upDownLeftRight: up (Up); down (Down); left (Left); right (Right) | type=normal |
| began-dragged-released-touch | touch is %0 | — | #0 下拉(dropdown)[touchedDraggedReleased] | touchedDraggedReleased: started (Pressed); dragged (Down); released (Released); down (Down) | type=normal；已弃用(deprecated) |
| touch-drag-release | %1 of %0 | — | #0 下拉(dropdown)[touchDragRelease]；#1 下拉(dropdown)[xy] | touchDragRelease: initial touch (Pressed); drag (code=""); release (Released); current touch (code="")<br>xy: x (X); y (Y) | type=normal；已弃用(deprecated) |
| touch-drag-release-actor | %1 %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[touchedDraggedReleased2] | touchedDraggedReleased2: touched (Pressed); is dragging (Down); released (Released); is touching (Down) | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| swipe-show-hide | %0 gestures | — | #0 下拉(dropdown)[enableDisable] | enableDisable: enable (enable); disable (disable) | type=action；已弃用(deprecated) |
| num-touches | # of touch points | — | — | — | type=normal；已弃用(deprecated) |

### 2.4 actors（131）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| actor-created-killed | the actor | — | — | — | type=normal；隐藏(hidden) |
| actor-entered-exited | the actor | — | — | — | type=normal；隐藏(hidden) |
| other-actor | other actor | — | — | — | type=normal；隐藏(hidden) |
| second-actor | 2nd actor | — | — | — | type=normal；隐藏(hidden) |
| this-actor | this actor | — | — | — | type=normal；隐藏(hidden) |
| first-actor | 1st actor | — | — | — | type=normal；隐藏(hidden) |
| collide-member-of-group | actor of group | — | — | — | type=normal；隐藏(hidden) |
| collide-actor-of-type | actor of type | — | — | — | type=normal；隐藏(hidden) |
| get-xy | %1 of %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[xyCenterScreen] | xyCenterScreen: x (X); y (Y); x-center (XCenter); y-center (YCenter); x (on screen) (ScreenX); y (on screen) (ScreenY) | type=normal；含 Actor 目标槽 ×1 |
| getdir | direction of %0 | 方向 | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| isonscreen | %0 is on screen | 是不是在银幕上? | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| set-xy | set %1 to %2 for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[xyCenterScreen]；#2 数值(number) | xyCenterScreen: x (X); y (Y); x-center (XCenter); y-center (YCenter); x (on screen) (ScreenX); y (on screen) (ScreenY) | type=action；含 Actor 目标槽 ×1 |
| setangle | point %0 towards %1 degrees | 面向 %0 度 | #0 Actor 目标槽；#1 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| rotate | turn %0 by %1 degrees | 旋转 %0 度 | #0 Actor 目标槽；#1 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| rotate2 | turn %0 by %1 degrees | 旋转 %0 度 | #0 Actor 目标槽；#1 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| get-dxy | %1 of %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[xyVelocity] | xyVelocity: x-speed (XVelocity); y-speed (YVelocity) | type=normal；含 Actor 目标槽 ×1 |
| set-dxy | set %1 to %2 for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[xyVelocity]；#2 数值(number) | xyVelocity: x-speed (XVelocity); y-speed (YVelocity) | type=action；含 Actor 目标槽 ×1 |
| setvel | set velocity to ( dir: %1 degrees , speed: %2 ) for %0 | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| push-shove | push %0 %1 towards ( x-dir: %2 y-dir: %3 ) at %4 force | — | #0 Actor 目标槽；#1 下拉(dropdown)[pushShove]；#2 数值(number)；#3 数值(number)；#4 数值(number) | pushShove: gently (push); sharply (applyImpulse) | type=action；含 Actor 目标槽 ×1 |
| push-shove2 | push %0 %1 towards %2 degrees at %3 force | — | #0 Actor 目标槽；#1 下拉(dropdown)[pushShove]；#2 数值(number)；#3 数值(number) | pushShove: gently (push); sharply (applyImpulse) | type=action；含 Actor 目标槽 ×1 |
| twist | twist %0 with %1 force | 使用 %0 力度来扭转 | #0 Actor 目标槽；#1 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| getangvel | turning speed of %0 | 角度速率 | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| setav | set turning speed to %1 for %0 | 将角度速率定为 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| toggle-grav | %1 gravity for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[enableDisableTF] | enableDisableTF: enable (true); disable (false) | type=action；含 Actor 目标槽 ×1 |
| toggle-rot | %1 rotation for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[enableDisable] | enableDisable: enable (enable); disable (disable) | type=action；含 Actor 目标槽 ×1 |
| set-fric-bounce | set %1 to %2 for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[physics]；#2 数值(number) | physics: friction (Friction); bounciness (Bounciness); mass (Mass); angular mass (AngularMass); linear damping (LinearDamping); angular damping (AngularDamping) | type=action；含 Actor 目标槽 ×1 |
| get-fric-bounce | %1 of %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[physics] | physics: friction (Friction); bounciness (Bounciness); mass (Mass); angular mass (AngularMass); linear damping (LinearDamping); angular damping (AngularDamping) | type=normal；含 Actor 目标槽 ×1 |
| die | kill %0 | 死去 | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| isalive | %0 is alive | 是不是活着的? | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| kill-leave-screen | kill %0 after leaving screen | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| get-wh | %1 of %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[widthHeightHalf] | widthHeightHalf: width (Width()); height (Height()); half-width (Width()/2); half-height (Height()/2) | type=normal；含 Actor 目标槽 ×1 |
| getatype | type of %0 | 演员类型 | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| getgroup | group of %0 | 组合 | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| setgroup | change group to %1 for %0 | 更改组合为 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| pick-type | %0 | — | #0 Actor 类型(actortype) | — | type=normal |
| pick-group | %0 | — | #0 下拉(dropdown)[supplier:actorgroups] | supplier:actorgroups（动态，选项由 actorgroups 决定） | type=normal；含动态下拉(supplier) |
| pick-type-by-name | actor type with name %0 | — | #0 文本(text) | — | type=normal |
| group-setresponse | set collision response of %0 and %1 to %2 | — | #0 Actor 组(actorgroup)；#1 Actor 组(actorgroup)；#2 下拉(dropdown)[responseType] | responseType: a sensor ("sensor"); solid ("solid") | type=action |
| ignore-screen-tolerance2 | make %0 active %1 | — | #0 Actor 目标槽；#1 下拉(dropdown)[alwaysSometimes] | alwaysSometimes: always (Always); on screen (Sometimes) | type=action；含 Actor 目标槽 ×1 |
| bullet-mode2 | %1 continuous collision detection for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[passOrNot] | passOrNot: enable (NotPass); disable (Pass) | type=action；含 Actor 目标槽 ×1 |
| addshape-rectangle | add rectangular collision shape ( x: %1 y: %2 w: %3 h: %4 ) to %0. | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| addshape-circle | add circular collision shape ( x: %1 y: %2 r: %3 ) to %0. | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| addshape-polygon | add polygonal collision shape to %0 with vertices... | — | #0 Actor 目标槽；#1 代码块(code-block) | — | type=wrapper；含 Actor 目标槽 ×1 |
| addshape-vertex | vertex ( x: %0 y: %1 ) | — | #0 数值(number)；#1 数值(number) | — | type=action |
| foreach-shape-fixture | collision shape | — | — | — | type=normal；隐藏(hidden) |
| shape-sensorsolid2 | make %1 %0 | — | #0 下拉(dropdown)[sensorSolid]；#1 碰撞形状(collision-shape) | sensorSolid: a sensor (true); solid (false) | type=action |
| shape-destroy2 | remove %0 | — | #0 碰撞形状(collision-shape) | — | type=action |
| shape-scale2 | scale %1 by %0% | — | #0 数值(number)；#1 碰撞形状(collision-shape) | — | type=action |
| shape-group | collision group of %0 | — | #0 碰撞形状(collision-shape) | — | type=normal |
| shape-setgroup | set collision group to %1 for %0 | — | #0 碰撞形状(collision-shape)；#1 Actor 组(actorgroup) | — | type=action |
| shape-last-added | last added shape for %0 | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| actor-set-prop | set actor value %1 for %0 to %2 | — | #0 Actor 目标槽；#1 文本(text)；#2 任意值(anything) | — | type=action；含 Actor 目标槽 ×1 |
| actor-get-prop | get actor value %1 for %0 | — | #0 Actor 目标槽；#1 文本(text) | — | type=normal；含 Actor 目标槽 ×1 |
| getanim | current animation for %0 | 当前的漫画 | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| is-anim | is animation playing for %0 | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| setanim | switch animation to %1 for %0 | 转换漫画至 %0 | #0 Actor 目标槽；#1 动画(animation) | — | type=action；含 Actor 目标槽 ×1 |
| set-frame | switch to frame %1 for %0 | — | #0 Actor 目标槽；#1 整数(int) | — | type=action；含 Actor 目标槽 ×1 |
| get-frame | get current frame for %0 | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| get-num-frames | get frame count for %0 | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| get-frame-duration | duration of frame %1 for %0 | — | #0 Actor 目标槽；#1 整数(int) | — | type=normal；含 Actor 目标槽 ×1 |
| set-frame-duration | set duration of frame %1 to %2 for %0 | — | #0 Actor 目标槽；#1 整数(int)；#2 整数(int) | — | type=action；含 Actor 目标槽 ×1 |
| getlayer | layer ID of %0 | 层面 | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| getlayername | layer name of %0 | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| setlayer2 | send %0 to layer with %1 : %2 | — | #0 Actor 目标槽；#1 下拉(dropdown)[layerIDs]；#2 任意值(anything) | layerIDs: ID (0); name (1) | type=action；含 Actor 目标槽 ×1 |
| backforward | send %0 %1 | — | #0 Actor 目标槽；#1 下拉(dropdown)[backForward] | backForward: back a layer (sendBackward); forward a layer (bringForward); to back (sendToBack); to front (bringToFront) | type=action；含 Actor 目标槽 ×1 |
| movewithinlayer | move %0 %1 within the layer | — | #0 Actor 目标槽；#1 下拉(dropdown)[moveWithinLayer] | moveWithinLayer: down (Down); up (Up); to the bottom (ToBottom); to the top (ToTop) | type=action；含 Actor 目标槽 ×1 |
| zindex | z-index of %0 within the layer | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| setzindex | set z-index within the layer of %0 to %1 | — | #0 Actor 目标槽；#1 整数(int) | — | type=action；含 Actor 目标槽 ×1 |
| actorswithinlayer2 | number of actors within the layer with %0 : %1 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| toggle-image | %1 sprite for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[showHideEnableDisable] | showHideEnableDisable: show (enable); hide (disable) | type=action；含 Actor 目标槽 ×1 |
| set-opacity | set opacity of %0 to %1% | — | #0 Actor 目标槽；#1 数值(number) | — | type=action；含 Actor 目标槽 ×1 |
| get-opacity | opacity of %0 | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| anchor-screen | anchor %0 to screen | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| unanchor-screen | unanchor %0 from screen | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| moveToBy | slide %0 %1 ( x: %2 y: %3 ) over %4 sec using %5 | — | #0 Actor 目标槽；#1 下拉(dropdown)[byTo]；#2 数值(number)；#3 数值(number)；#4 数值(number)；#5 下拉(dropdown)[easing] | byTo: by (By); to (To)<br>easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；含 Actor 目标槽 ×1 |
| spinToBy | spin %0 %1 %2 degrees over %3 sec using %4 | — | #0 Actor 目标槽；#1 下拉(dropdown)[byTo]；#2 数值(number)；#3 数值(number)；#4 下拉(dropdown)[easing] | byTo: by (By); to (To)<br>easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；含 Actor 目标槽 ×1 |
| fadeInOut | fade %1 %0 over %2 sec using %3 | — | #0 Actor 目标槽；#1 下拉(dropdown)[inOut]；#2 数值(number)；#3 下拉(dropdown)[easing] | inOut: in (1); out (0)<br>easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；含 Actor 目标槽 ×1 |
| fadeTo | fade %0 to %1% over %2 sec using %3 | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；含 Actor 目标槽 ×1 |
| scaleTo | grow %0 to ( w: %1% h: %2% ) over %3 sec using %4 | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；含 Actor 目标槽 ×1 |
| set-blend-actor | set blend mode for %0 to %1 | — | #0 Actor 目标槽；#1 下拉(dropdown)[blend] | blend: Add (BlendMode.ADD); Alpha (BlendMode.ALPHA); Darken (BlendMode.DARKEN); Difference (BlendMode.DIFFERENCE); Erase (BlendMode.ERASE); Hardlight (BlendMode.HARDLIGHT); Invert (BlendMode.INVERT); Lighten (BlendMode.LIGHTEN); Multiply (BlendMode.MULTIPLY); Normal (BlendMode.NORMAL); Overlay (BlendMode.OVERLAY); Screen (BlendMode.SCREEN); Subtract (BlendMode.SUBTRACT) | type=action；含 Actor 目标槽 ×1 |
| apply-filter | apply effect %1 to %0 | — | #0 Actor 目标槽；#1 滤镜(filter) | — | type=action；含 Actor 目标槽 ×1 |
| clear-filter | remove all effects from %0 | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| filter-tint | tint using %0 at %1% | — | #0 颜色(color)；#1 数值(number) | — | type=normal |
| filter-hsb | adjust hue by %0 degrees | — | #0 数值(number) | — | type=normal |
| filter-sat | set saturation to %0% | — | #0 数值(number) | — | type=normal |
| filter-bright | adjust brightness by %0% | — | #0 数值(number) | — | type=normal |
| filter-grayscale | make grayscale | — | — | — | type=normal |
| filter-negative | make negative | — | — | — | type=normal |
| filter-sepia | make sepia | — | — | — | type=normal |
| recycle | recycle %0 | — | #0 Actor 目标槽 | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| ignoregrav | %0 ignores gravity | 不要地心吸力? | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getx | x of %0 | x座标 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| gety | y of %0 | y座标 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getxc | x-center of %0 | x座标的中心 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getyc | y-center of %0 | y座标的中心 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getsx | x (on screen) of %0 | 銀幕上x的座標 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getsy | y (on screen) of %0 | 銀幕上y的座標 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getdx | x-speed of %0 | x的速率 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getdy | y-speed of %0 | y的速率 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getwidth | width of %0 | 闊度 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| getheight | height of %0 | 高度 | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| gethwidth | half width of %0 | — | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| gethheight | half height of %0 | — | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| setlayer | send %0 to layer with ID %1 | 将层面定为 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| actorswithinlayer | number of actors within the layer with ID %0 | — | #0 数值(number) | — | type=normal；已弃用(deprecated) |
| setx | set x to %1 for %0 | 将x座标定为 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| sety | set y to %1 for %0 | 将y座标定为 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| setdx | set x-speed to %1 for %0 | 将x速率定为 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| setdy | set y-speed to %1 for %0 | 将y速率定为 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| changeav | change turning speed by %1 for %0 | 将角度速率增加 %0 | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| backone | send %0 backward | — | #0 Actor 目标槽 | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| forwardone | bring %0 forward | — | #0 Actor 目标槽 | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| toback | send %0 to back | — | #0 Actor 目标槽 | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| tofront | bring %0 to front | — | #0 Actor 目标槽 | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| setcamanchor | set anchor to ( x: %1 y: %2 ) for %0 | 将镜头支撑定立于 ( %0 , %1 ) | #0 Actor 目标槽；#1 数值(number)；#2 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| actor-is-paused | %0 is paused | — | #0 Actor 目标槽 | — | type=normal；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| set-friction | set friction to %1 for %0 | — | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| set-bounciness | set bounciness to %1 for %0 | — | #0 Actor 目标槽；#1 数值(number) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| moveTo | slide %0 to ( x: %1 y: %2 ) over %3 sec using %4 | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| moveBy | slide %0 by ( x: %1 y: %2 ) over %3 sec using %4 | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| spinTo | spin %0 to %1 degrees over %2 sec using %3 | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| spinBy | spin %0 by %1 degrees over %2 sec using %3 | — | #0 Actor 目标槽；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| fadeIn | fade in %0 over %1 sec using %2 | — | #0 Actor 目标槽；#1 数值(number)；#2 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| fadeOut | fade out %0 over %1 sec using %2 | — | #0 Actor 目标槽；#1 数值(number)；#2 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| filter-tint2 | tint using %0 at %1% | — | #0 下拉(dropdown)[supplier:var:color]；#1 数值(number) | supplier:var:color（动态，选项由 var:color 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| string-to-anim | as animation %0 | — | #0 任意值(anything) | — | type=normal；已弃用(deprecated) |
| ignore-screen-tolerance | make %0 always active | — | #0 Actor 目标槽 | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| bullet-mode | enable continuous collision detection for %0 | — | #0 Actor 目标槽 | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| shape-sensorsolid | make the shape %0 | — | #0 下拉(dropdown)[sensorSolid] | sensorSolid: a sensor (true); solid (false) | type=action；已弃用(deprecated)；英文帮助缺失 |
| shape-destroy | remove the shape | — | — | — | type=action；已弃用(deprecated)；英文帮助缺失 |
| shape-scale | scale the shape by %0% | — | #0 数值(number) | — | type=action；已弃用(deprecated)；英文帮助缺失 |

### 2.5 flow（22）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| if | if %0 | 如果 %0 | #0 布尔(boolean)；#1 代码块(code-block) | — | type=wrapper |
| else | otherwise | — | #0 代码块(code-block) | — | type=wrapper |
| else-if | otherwise if %0 | — | #0 布尔(boolean)；#1 代码块(code-block) | — | type=wrapper |
| stop | stop | 停止 | — | — | type=action；isBottom |
| repeat | repeat %0 times %2 | 重复执行 %0 次 | #0 整数(int)；#1 代码块(code-block)；#2 附着积木(attached-block)[loopindex] | — | type=wrapper；isLoop |
| repeatu | repeat until %0 | 重复执行直到 %0 | #0 布尔(boolean)；#1 代码块(code-block) | — | type=wrapper；isLoop |
| while | while %0 | 当 %0 | #0 布尔(boolean)；#1 代码块(code-block) | — | type=wrapper；isLoop |
| break | exit loop | 脱离环圈 | — | — | type=action；isBottom |
| continue | return to start of loop | 略过 | — | — | type=action；isBottom |
| dolater | do after %0 seconds | 过 %0 秒之后做 | #0 数值(number)；#1 代码块(code-block) | — | type=wrapper |
| periodic | do every %0 seconds | 每 %0 秒做 | #0 数值(number)；#1 代码块(code-block) | — | type=wrapper |
| cancel | cancel | — | — | — | type=action；isBottom |
| foreach-shape | for each %2 of %0 | — | #0 Actor 目标槽；#1 代码块(code-block)；#2 附着积木(attached-block)[foreach-shape-fixture] | — | type=wrapper；含 Actor 目标槽 ×1 |
| actors-on-screen | for each %1 | — | #0 代码块(code-block)；#1 附着积木(attached-block)[actor-on-screen] | — | type=wrapper；isLoop |
| actors-in-region | for each %2 %0 | — | #0 区域(region)；#1 代码块(code-block)；#2 附着积木(attached-block)[actor-in-region] | — | type=wrapper；isLoop |
| actors-of-type3 | for each %2 %0 | — | #0 Actor 类型(actortype)；#1 代码块(code-block)；#2 附着积木(attached-block)[actor-of-type] | — | type=wrapper；isLoop |
| actors-in-group | for each %2 %0 | — | #0 Actor 组(actorgroup)；#1 代码块(code-block)；#2 附着积木(attached-block)[actor-in-group] | — | type=wrapper；isLoop |
| for-each | for each %2 in %0 | — | #0 列表(list)；#1 代码块(code-block)；#2 附着积木(attached-block)[for-each-item] | — | type=wrapper；isLoop |
| map-as-list | %1 of %0 as list | — | #0 映射(map)；#1 下拉(dropdown)[keyValue] | keyValue: keys (keys); values (values) | type=normal |
| for-each-map | for each %1 %3 in %0 | — | #0 映射(map)；#1 下拉(dropdown)[inKeyValue]；#2 代码块(code-block)；#3 附着积木(attached-block)[for-each-item] | inKeyValue: key (.keys()); value (code="") | type=wrapper；isLoop |
| collision-foreach | for each collision point... | — | #0 代码块(code-block) | — | type=wrapper；isLoop |
| return | return %0 | — | #0 任意值(anything) | — | type=action；isBottom |

### 2.6 numbers（45）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| and | %0 and %1 | %0 与 %1 | #0 布尔(boolean)；#1 布尔(boolean) | — | type=normal |
| or | %0 or %1 | %0 或 %1 | #0 布尔(boolean)；#1 布尔(boolean) | — | type=normal |
| not | not %0 | 不是 %0 | #0 布尔(boolean) | — | type=normal |
| true | true | — | — | — | type=normal |
| false | false | — | — | — | type=normal |
| eq | %0 \eq %1 | %0 \eq %1 | #0 任意值(anything)；#1 任意值(anything) | — | type=normal |
| noteq | %0 \neq %1 | %0 \neq %1 | #0 任意值(anything)；#1 任意值(anything) | — | type=normal |
| less | %0 < %1 | %0 < %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| lesseq | %0 \leq %1 | %0 \leq %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| more | %0 > %1 | %0 < %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| moreeq | %0 \geq %1 | %0 \geq %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| as-boolean | %0 as boolean | — | #0 任意值(anything) | — | type=normal |
| loopindex | current loop count | — | — | — | type=normal；隐藏(hidden) |
| eq2 | %0 same as %1 | — | #0 任意值(anything)；#1 任意值(anything) | — | type=normal；已弃用(deprecated) |
| plus | %0 + %1 | %0 + %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| minus | %0 - %1 | %0 - %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| times | %0 x %1 | %0 x %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| div | %0 / %1 | %0 / %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| neg | negate %0 | — | #0 数值(number) | — | type=normal |
| mod | remainder of %0 / %1 | %0 除以 %1 的余数 | #0 数值(number)；#1 数值(number) | — | type=normal |
| randint | random integer between %0 and %1 | 在 %0 到 %1 间随机挑选一个数 | #0 整数(int)；#1 整数(int) | — | type=normal |
| random | random float between 0.0 and 1.0 | 随机挑选一个数float??? | — | — | type=normal |
| randomfloat | random float between %0 and %1 | — | #0 数值(number)；#1 数值(number) | — | type=normal |
| incdec | %1 %0 by %2 | — | #0 下拉(dropdown)[supplier:var:number]；#1 下拉(dropdown)[incDec]；#2 数值(number) | supplier:var:number（动态，选项由 var:number 决定）<br>incDec: increment (+); decrement (-) | type=action；含动态下拉(supplier) |
| abs | absolute value of %0 | 绝对值 %0 | #0 数值(number) | — | type=normal |
| minmax | %0 of %1 and %2 | — | #0 下拉(dropdown)[smallerLarger]；#1 数值(number)；#2 数值(number) | smallerLarger: smaller (min); larger (max) | type=normal |
| roundnew | %0 %1 | — | #0 下拉(dropdown)[round]；#1 数值(number) | round: round (round); floor of (floor); ceiling of (ceil) | type=normal |
| as-number | %0 as number | — | #0 任意值(anything) | — | type=normal |
| to-degreesradians | %1 as %0 | — | #0 下拉(dropdown)[degreesRadians]；#1 数值(number) | degreesRadians: degrees (DEG); radians (RAD) | type=normal |
| pi | Pi | Pi | — | — | type=normal |
| e | e | e | — | — | type=normal |
| trig-master | %0 ( %1 %2 ) | — | #0 下拉(dropdown)[trig]；#1 数值(number)；#2 下拉(dropdown)[degreesRadiansInline] | trig: sin (sin); cos (cos); tan (tan); asin (asin); acos (acos); atan (atan)<br>degreesRadiansInline: degrees (* Utils.RAD); radians (code="") | type=normal |
| atan2 | atan2 ( y: %0 x: %1 ) | — | #0 数值(number)；#1 数值(number) | — | type=normal |
| sqrt | sqrt %0 | 平方根 %0 | #0 数值(number) | — | type=normal |
| pow | %0 ^ %1 | %0 ^ %1 | #0 数值(number)；#1 数值(number) | — | type=normal |
| lnexp | %0 %1 | — | #0 下拉(dropdown)[lnExp]；#1 数值(number) | lnExp: ln (log); e^ (exp) | type=normal |
| increment | increment %0 by %1 | — | #0 下拉(dropdown)[supplier:var:number]；#1 数值(number) | supplier:var:number（动态，选项由 var:number 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| decrement | decrement %0 by %1 | — | #0 下拉(dropdown)[supplier:var:number]；#1 数值(number) | supplier:var:number（动态，选项由 var:number 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| min | smaller of %0 and %1 | %0 和 %1 之间的小数值 | #0 数值(number)；#1 数值(number) | — | type=normal；已弃用(deprecated) |
| max | larger of %0 and %1 | %0 和 %1 之间的大数值 | #0 数值(number)；#1 数值(number) | — | type=normal；已弃用(deprecated) |
| ln | ln %0 | ln %0 | #0 数值(number) | — | type=normal；已弃用(deprecated) |
| exp | e^ %0 | e^ %0 | #0 数值(number) | — | type=normal；已弃用(deprecated) |
| to-degrees | %0 as degrees | — | #0 数值(number) | — | type=normal；已弃用(deprecated) |
| to-radians | %0 as radians | — | #0 数值(number) | — | type=normal；已弃用(deprecated) |
| str-same | %0 \eq %1 | %0 \eq %1 | #0 任意值(anything)；#1 任意值(anything) | — | type=normal；已弃用(deprecated) |

### 2.7 debug（21）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| print | print %0 | 发表 %0 | #0 任意值(anything) | — | type=action |
| debug-draw | %0 debug drawing | — | #0 下拉(dropdown)[enableDisable] | enableDisable: enable (enable); disable (disable) | type=action |
| code-short | Code: %0 | — | #0 代码(code) | — | type=normal |
| custom-code | Code: %0 | — | #0 代码(code) | — | type=action |
| code-long | Code: %0 | — | #0 代码(code) | — | type=action |
| game-url | game URL | — | — | — | type=normal |
| stepsize | step size | 阶段大小 | — | — | type=normal |
| language | language | — | — | — | type=normal |
| null | null | — | — | — | type=normal |
| is-platform | running on %0 | — | #0 下拉(dropdown)[allPlatforms] | allPlatforms: Flash (flash); HTML5 (html5); Desktop (desktop); iOS (ios); Android (android); Web ((flash \|\| html5)); Mobile (mobile); Windows (windows); Mac (mac); Linux (linux) | type=normal |
| is-device2 | running on %0 | — | #0 下拉(dropdown)[allDevices2] | allDevices2: 3.5" iPhone (320x480, 640x960) (Engine.isStandardIOS); 4" iPhone (640x1136) (Engine.isExtendedIOS); 4.7" iPhone (750x1334) (Engine.isIPhone6); 5.5" iPhone (1242x2208) (Engine.isIPhone6Plus); iPad (768x1024, 1536x2048) (Engine.isTabletIOS); 5.8" iPhone X (1125x2436) (Engine.isIPhoneX); 6.5" iPhone X Max (1242x2688) (Engine.isIPhoneXMax); 6.1" iPhone XR (828x1792) (Engine.isIPhoneXR) | type=normal |
| do-on-platform | do only on %0 | — | #0 下拉(dropdown)[allPlatforms]；#1 代码块(code-block) | allPlatforms: Flash (flash); HTML5 (html5); Desktop (desktop); iOS (ios); Android (android); Web ((flash \|\| html5)); Mobile (mobile); Windows (windows); Mac (mac); Linux (linux) | type=wrapper |
| exit-game | exit game | — | — | — | type=action |
| load-unload-atlas | %0 atlas with ID %1 | — | #0 下拉(dropdown)[loadUnload]；#1 整数(int) | loadUnload: load (load); unload (unload) | type=action |
| atlas-loaded | atlas with ID %0 is loaded | — | #0 整数(int) | — | type=normal |
| fps | set framerate to %0 | 将画面速率定为 %0 | #0 数值(number) | — | type=action；已弃用(deprecated) |
| show-fps | %0 framerate counter | — | #0 下拉(dropdown)[showHide] | showHide: hide (hide); show (show) | type=action；已弃用(deprecated) |
| toggle-flxcont | %0 default Flixel hotkeys | — | #0 下拉(dropdown)[enableDisable] | enableDisable: enable (enable); disable (disable) | type=action；已弃用(deprecated) |
| toggle-flxpause | %0 pause on losing focus | — | #0 下拉(dropdown)[enableDisable] | enableDisable: enable (enable); disable (disable) | type=action；已弃用(deprecated) |
| is-iphone-ipad | running on %0 | — | #0 下拉(dropdown)[iPhoneiPad] | iPhoneiPad: iPhone (iPhone); iPad (iPad) | type=normal；已弃用(deprecated) |
| is-device | running on %0 | — | #0 下拉(dropdown)[allDevices] | allDevices: 3.5" iPhone (320x480, 640x960) (Engine.isStandardIOS); 4" iPhone (640x1136) (Engine.isExtendedIOS); iPad (768x1024, 1536x2048) (Engine.isTabletIOS) | type=normal；已弃用(deprecated) |

### 2.8 comment（3）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| comment-short | comment: %0 | — | #0 代码(code) | — | type=action |
| comment-long | comment: %0 | — | #0 代码(code) | — | type=action |
| comment-wrapper | comment: %0 | — | #0 代码(code)；#1 代码块(code-block) | — | type=wrapper |

### 2.9 scene（124）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| create-actor3 | create %0 at ( x: %1 y: %2 ) at %3 | 创作演员 %0 于 x座标: %1 y座标: %2 | #0 Actor 类型(actortype)；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[layers] | layers: Front (Script.FRONT); Middle (Script.MIDDLE); Back (Script.BACK) | type=action |
| create-actor-on-layer | create %0 at ( x: %1 y: %2 ) on layer with %3 : %4 | — | #0 Actor 类型(actortype)；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[layerIDs]；#4 任意值(anything) | layerIDs: ID (0); name (1) | type=action |
| actor | %0 | %0 | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| actor-on-screen | actor on screen | — | — | — | type=normal；隐藏(hidden) |
| actor-in-region | actor inside region | — | — | — | type=normal；隐藏(hidden) |
| actor-of-type | actor of type | — | — | — | type=normal；隐藏(hidden) |
| actor-in-group | actor of group | — | — | — | type=normal；隐藏(hidden) |
| scene-change-color | switch to %0 and %1 for %2 secs using %3 and %4 for %5 secs using %6 | — | #0 场景(scene)；#1 下拉(dropdown)[outTransitions]；#2 数值(number)；#3 颜色(color)；#4 下拉(dropdown)[inTransitions]；#5 数值(number)；#6 颜色(color) | outTransitions: Fade Out（变为暗淡） (createFadeOut); Blinds Out (createBlindsOut); Bubbles Out (createBubblesOut); Spotlight Out (createCircleOut); Blur Out (createPixelizeOut); Box Out (createRectangleOut)<br>inTransitions: Fade In（变为清晰） (createFadeIn); Blinds In (createBlindsIn); Bubbles In (createBubblesIn); Spotlight In (createCircleIn); Blur In (createPixelizeIn); Box In (createRectangleIn) | type=action |
| scene-change-through | switch to %0 and %1 for %2 secs | — | #0 场景(scene)；#1 下拉(dropdown)[throughTransitions]；#2 数值(number) | throughTransitions: Crossfade (createCrossfadeTransition); Slide Up (createSlideUpTransition); Slide Down (createSlideDownTransition); Slide Left (createSlideLeftTransition); Slide Right (createSlideRightTransition) | type=action |
| scene-reload-color | reload and %0 for %1 secs using %2 and %3 for %4 secs using %5 | — | #0 下拉(dropdown)[outTransitions]；#1 数值(number)；#2 颜色(color)；#3 下拉(dropdown)[inTransitions]；#4 数值(number)；#5 颜色(color) | outTransitions: Fade Out（变为暗淡） (createFadeOut); Blinds Out (createBlindsOut); Bubbles Out (createBubblesOut); Spotlight Out (createCircleOut); Blur Out (createPixelizeOut); Box Out (createRectangleOut)<br>inTransitions: Fade In（变为清晰） (createFadeIn); Blinds In (createBlindsIn); Bubbles In (createBubblesIn); Spotlight In (createCircleIn); Blur In (createPixelizeIn); Box In (createRectangleIn) | type=action |
| scene-reload-through | reload and %0 for %1 secs | — | #0 下拉(dropdown)[throughTransitions]；#1 数值(number) | throughTransitions: Crossfade (createCrossfadeTransition); Slide Up (createSlideUpTransition); Slide Down (createSlideDownTransition); Slide Left (createSlideLeftTransition); Slide Right (createSlideRightTransition) | type=action |
| scenebyname | scene with name %0 | — | #0 文本(text) | — | type=normal |
| is-transitioning | scene is transitioning | — | — | — | type=normal |
| create-actor3-next | create %0 at ( x: %1 y: %2 ) at %3 in next scene | — | #0 Actor 类型(actortype)；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[layers] | layers: Front (Script.FRONT); Middle (Script.MIDDLE); Back (Script.BACK) | type=action |
| pause-unpause | %0 game | — | #0 下拉(dropdown)[pauseUnpause] | pauseUnpause: pause (pause); unpause (unpause) | type=action |
| is-paused | game is paused | — | — | — | type=normal |
| region | %0 | %0 | #0 区域(region) | — | type=normal |
| is-in-region | %0 is inside %1 | — | #0 Actor 目标槽；#1 区域(region) | — | type=normal；含 Actor 目标槽 ×1 |
| create-region | create region at ( x: %0 y: %1 ) with ( w: %2 h: %3 ) | 创作范围于 x座标: %0 y座标: %1 阔度: %2 高度: %3 | #0 数值(number)；#1 数值(number)；#2 数值(number)；#3 数值(number) | — | type=action |
| create-circular-region | create circular region at ( x: %0 y: %1 ) with radius: %2 | — | #0 数值(number)；#1 数值(number)；#2 数值(number) | — | type=action |
| delete-region | delete %0 | — | #0 区域(region) | — | type=action |
| move-region | move %0 to ( x: %1 y: %2 ) | 移动 %0 至 %1 | #0 区域(region)；#1 数值(number)；#2 数值(number) | — | type=action |
| follow-region | make %0 follow %1 | 使 %0 跟随 %1 | #0 区域(region)；#1 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| reset-region | reset size of %0 | — | #0 区域(region) | — | type=action |
| resize-region1 | set diameter of %0 to %1 px | — | #0 区域(region)；#1 数值(number) | — | type=action |
| resize-region2 | set size of %0 to ( w: %1 h: %2 ) | — | #0 区域(region)；#1 数值(number)；#2 数值(number) | — | type=action |
| get-region-pos | %1 of %0 | — | #0 区域(region)；#1 下拉(dropdown)[allPositions] | allPositions: x (X); y (Y); x-center (XCenter); y-center (YCenter) | type=normal |
| get-region-size | %1 of %0 | — | #0 区域(region)；#1 下拉(dropdown)[widthHeight] | widthHeight: width (Width); height (Height) | type=normal |
| grav-xy | %0 gravity | — | #0 下拉(dropdown)[grav] | grav: horizontal (x); vertical (y) | type=normal |
| setgrav | set gravity to ( x-dir: %0 y-dir: %1 ) | 将地心吸力定立于 ( %0 , %1 ) | #0 数值(number)；#1 数值(number) | — | type=action |
| tile-wh | tile %0 | — | #0 下拉(dropdown)[widthHeight] | widthHeight: width (Width); height (Height) | type=normal |
| tile-coord-at | get %0 coordinate of %1 in scene | — | #0 下拉(dropdown)[columnRow]；#1 数值(number) | columnRow: column (x) (0); row (y) (1) | type=normal |
| set-tile-at2 | set tile at row: %0 col: %1 layer %2 : %3 using tile ID %5 from tileset ID %4 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything)；#4 整数(int)；#5 整数(int) | layerIDs: ID (0); name (1) | type=action |
| tile-exists-at2 | tile exists at row: %0 col: %1 layer %2 : %3 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| tileID-at2 | ID for tile at row: %0 col: %1 layer %2 : %3 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| tileCollisionAt2 | tile collision shape found at row: %0 col: %1 layer %2 : %3 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| tileColID-at2 | collision ID for tile at row: %0 col: %1 layer %2 : %3 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| tilesetID-at2 | ID for tile's tileset at row: %0 col: %1 layer %2 : %3 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| remove-tile-at2 | remove tile at row: %0 col: %1 layer %2 : %3 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything) | layerIDs: ID (0); name (1) | type=action |
| tile-data-at2 | data for tile at row: %0 col: %1 layer %2 : %3 | — | #0 整数(int)；#1 整数(int)；#2 下拉(dropdown)[layerIDs]；#3 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| scene-wh | scene %0 | — | #0 下拉(dropdown)[sceneWidthHeight] | sceneWidthHeight: width (pixels) (getSceneWidth()); height (pixels) (getSceneHeight()); width (tiles) (Std.int(getSceneWidth()/getTileWidth())); height (tiles) (Std.int(getSceneHeight()/getTileHeight())) | type=normal |
| scenename | scene name | — | — | — | type=normal |
| screen-xy | %0 of camera | — | #0 下拉(dropdown)[allPositions] | allPositions: x (X); y (Y); x-center (XCenter); y-center (YCenter) | type=normal |
| safe-area-insets | safe area %0 inset | — | #0 下拉(dropdown)[topBottomLeftRight] | topBottomLeftRight: top (top); bottom (bottom); left (left); right (right) | type=normal |
| camera-move | move camera center to ( x: %0 y: %1 ) | — | #0 数值(number)；#1 数值(number) | — | type=action |
| camera-follow | move camera center to %0 | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| shake-start | shake screen for %1 sec with intensity %0% | — | #0 数值(number)；#1 数值(number) | — | type=action |
| shake-stop | stop shaking screen | — | — | — | type=action |
| set-color-bg | set color background to solid color %0 | — | #0 颜色(color) | — | type=action |
| set-grad-bg | set color background to vertical gradient with %0 and %1 | — | #0 颜色(color)；#1 颜色(color) | — | type=action |
| layer-exists | layer with %0 : %1 exists | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| set-bg-speed | set autoscroll speed for background with %0 : %1 to ( x: %2 y: %3 ) | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything)；#2 数值(number)；#3 数值(number) | layerIDs: ID (0); name (1) | type=action |
| set-layer-scrollfactor | set scroll factor for layer with %0 : %1 to ( x: %2 y: %3 ) | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything)；#2 数值(number)；#3 数值(number) | layerIDs: ID (0); name (1) | type=action |
| showhide-layer2 | %0 layer with %1 : %2 | — | #0 下拉(dropdown)[showHide]；#1 下拉(dropdown)[layerIDs]；#2 任意值(anything) | showHide: hide (hide); show (show)<br>layerIDs: ID (0); name (1) | type=action |
| fadeTo-layer2 | fade layer with %0 : %1 to %2% over %3 secs | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything)；#2 数值(number)；#3 数值(number) | layerIDs: ID (0); name (1) | type=action |
| layer-alpha | opacity of layer with %0 : %1 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| set-blend-layer2 | set blend mode for layer with %0 : %1 to %2 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything)；#2 下拉(dropdown)[blend] | layerIDs: ID (0); name (1)<br>blend: Add (BlendMode.ADD); Alpha (BlendMode.ALPHA); Darken (BlendMode.DARKEN); Difference (BlendMode.DIFFERENCE); Erase (BlendMode.ERASE); Hardlight (BlendMode.HARDLIGHT); Invert (BlendMode.INVERT); Lighten (BlendMode.LIGHTEN); Multiply (BlendMode.MULTIPLY); Normal (BlendMode.NORMAL); Overlay (BlendMode.OVERLAY); Screen (BlendMode.SCREEN); Subtract (BlendMode.SUBTRACT) | type=action |
| set-bg-image | change image for background layer with %0 : %1 to %2 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything)；#2 图片(image) | layerIDs: ID (0); name (1) | type=action |
| create-tile-layer | create tile layer with name %0 at z-index %1 | — | #0 文本(text)；#1 整数(int) | — | type=action |
| create-bglayer-from-bg | create background layer with name %1 using background %0 at z-index %2 | — | #0 文本(text)；#1 文本(text)；#2 整数(int) | — | type=action |
| create-bglayer-from-image | create %1 background layer with name %2 using %0 at z-index %3 | — | #0 图片(image)；#1 下拉(dropdown)[tiled]；#2 文本(text)；#3 整数(int) | tiled: tiled (true); non-tiled (false) | type=action |
| remove-layer | remove layer with %0 : %1 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything) | layerIDs: ID (0); name (1) | type=action |
| set-layer-order | set z-index of layer with %0 : %1 to %2 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything)；#2 整数(int) | layerIDs: ID (0); name (1) | type=action |
| get-layer-order | z-index of layer with %0 : %1 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything) | layerIDs: ID (0); name (1) | type=normal |
| numlayers | number of layers | — | — | — | type=normal |
| offscreen | set offscreen bounds to ( top: %0 left: %1 bot: %2 right: %3 ) | 将银幕以外容限定立于 %0 %1 %2 %3 | #0 整数(int)；#1 整数(int)；#2 整数(int)；#3 整数(int) | — | type=action |
| shader-apply | apply %0 to game | — | #0 着色器(shader) | — | type=action |
| shader-clear | clear shaders from game | — | — | — | type=action |
| shader-hud | toggle shaders for HUD layer | — | — | — | type=action |
| shader-combine | %0 + %1 | — | #0 着色器(shader)；#1 着色器(shader) | — | type=normal |
| shader-combine3 | %0 + %1 + %2 | — | #0 着色器(shader)；#1 着色器(shader)；#2 着色器(shader) | — | type=normal |
| shader-combine4 | %0 + %1 + %2 + %3 | — | #0 着色器(shader)；#1 着色器(shader)；#2 着色器(shader)；#3 着色器(shader) | — | type=normal |
| shader-file | shader from file: %0 | — | #0 文本(text) | — | type=normal |
| shader-text | shader from code: %0 | — | #0 代码(code) | — | type=normal |
| shader-set | set %1 for %0 to %2 | — | #0 着色器(shader)；#1 文本(text)；#2 任意值(anything) | — | type=action |
| shader-tween | change %1 for %0 to %2 over %3 sec using %4 | — | #0 着色器(shader)；#1 文本(text)；#2 数值(number)；#3 数值(number)；#4 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action |
| shader-time | set time scale to %1 for %0 | — | #0 着色器(shader)；#1 数值(number) | — | type=action |
| shader-hue | adjust hue by %0 degrees | — | #0 数值(number) | — | type=normal |
| shader-csb | set %0 to %1% | — | #0 下拉(dropdown)[csb]；#1 数值(number) | csb: contrast (contrast); saturation (saturation); brightness (brightness) | type=normal |
| shader-tint | tint using %0 at %1% | — | #0 颜色(color)；#1 数值(number) | — | type=normal |
| shader-filters | %0 filter | — | #0 下拉(dropdown)[filters] | filters: grayscale (Grayscale); invert (Invert); sepia (Sepia) | type=normal |
| shader-blur | blur by ( x: %1 y: %2 ), %0 pixels | — | #0 数值(number)；#1 数值(number)；#2 数值(number) | — | type=normal |
| shader-sharpen | sharpen by %0 | — | #0 数值(number) | — | type=normal |
| shader-bloom | bloom filter | — | — | — | type=normal |
| shader-grain | add grain | — | — | — | type=normal |
| shader-scanline | add scanlines with width: %0 px | — | #0 数值(number) | — | type=normal |
| create-recycled-actor | create recycled %0 at ( x: %1 y: %2 ) at %3 | — | #0 Actor 类型(actortype)；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[layers] | layers: Front (Script.FRONT); Middle (Script.MIDDLE); Back (Script.BACK) | type=action；已弃用(deprecated) |
| joint | %0 | %0 | #0 关节(joint) | — | type=normal |
| gravx | horizontal gravity | x座标地心吸力 | — | — | type=normal；已弃用(deprecated) |
| gravy | vertical gravity | y座标地心吸力 | — | — | type=normal；已弃用(deprecated) |
| scenew | scene width | — | — | — | type=normal；已弃用(deprecated) |
| sceneh | scene height | — | — | — | type=normal；已弃用(deprecated) |
| scenewt | scene width (in tiles) | — | — | — | type=normal；已弃用(deprecated) |
| sceneht | scene height (in tiles) | — | — | — | type=normal；已弃用(deprecated) |
| tilew | tile width | — | — | — | type=normal；已弃用(deprecated) |
| tileh | tile height | — | — | — | type=normal；已弃用(deprecated) |
| set-tile-at | set tile at row: %0 col: %1 layer ID %2 using tile ID %4 from tileset ID %3 | — | #0 整数(int)；#1 整数(int)；#2 数值(number)；#3 数值(number)；#4 数值(number) | — | type=action；已弃用(deprecated) |
| tile-exists-at | tile exists at row: %0 col: %1 layer ID %2 | — | #0 整数(int)；#1 整数(int)；#2 数值(number) | — | type=normal；已弃用(deprecated) |
| tileID-at | ID for tile at row: %0 col: %1 layer ID %2 | — | #0 整数(int)；#1 整数(int)；#2 数值(number) | — | type=normal；已弃用(deprecated) |
| tileCollisionAt | tile collision shape found at row: %0 col: %1 layer ID %2 | — | #0 整数(int)；#1 整数(int)；#2 数值(number) | — | type=normal；已弃用(deprecated) |
| tileColID-at | collision ID for tile at row: %0 col: %1 layer ID %2 | — | #0 整数(int)；#1 整数(int)；#2 数值(number) | — | type=normal；已弃用(deprecated) |
| tilesetID-at | ID for tile's tileset at row: %0 col: %1 layer ID %2 | — | #0 整数(int)；#1 整数(int)；#2 数值(number) | — | type=normal；已弃用(deprecated) |
| remove-tile-at | remove tile at row: %0 col: %1 layer ID %2 | — | #0 整数(int)；#1 整数(int)；#2 数值(number) | — | type=action；已弃用(deprecated) |
| tile-data-at | data for tile at row: %0 col: %1 layer ID %2 | — | #0 整数(int)；#1 整数(int)；#2 数值(number) | — | type=normal；已弃用(deprecated) |
| showhide-layer | %0 layer with ID : %1 | — | #0 下拉(dropdown)[showHide]；#1 数值(number) | showHide: hide (hide); show (show) | type=action；已弃用(deprecated) |
| show-layer | show layer %0 | — | #0 数值(number) | — | type=action；已弃用(deprecated) |
| hide-layer | hide layer %0 | — | #0 数值(number) | — | type=action；已弃用(deprecated) |
| fadeTo-layer | fade layer with ID : %0 to %1% over %2 secs | — | #0 数值(number)；#1 数值(number)；#2 数值(number) | — | type=action；已弃用(deprecated) |
| screenw | screen width | 银幕阔度 | — | — | type=normal；已弃用(deprecated) |
| screenh | screen height | 银幕高度 | — | — | type=normal；已弃用(deprecated) |
| screenx | x of camera | 银幕上x的座标 | — | — | type=normal；已弃用(deprecated) |
| screeny | y of camera | 银幕上y的座标 | — | — | type=normal；已弃用(deprecated) |
| set-blend-layer | set blend mode for layer with ID : %0 to %1 | — | #0 数值(number)；#1 下拉(dropdown)[blend] | blend: Add (BlendMode.ADD); Alpha (BlendMode.ALPHA); Darken (BlendMode.DARKEN); Difference (BlendMode.DIFFERENCE); Erase (BlendMode.ERASE); Hardlight (BlendMode.HARDLIGHT); Invert (BlendMode.INVERT); Lighten (BlendMode.LIGHTEN); Multiply (BlendMode.MULTIPLY); Normal (BlendMode.NORMAL); Overlay (BlendMode.OVERLAY); Screen (BlendMode.SCREEN); Subtract (BlendMode.SUBTRACT) | type=action；已弃用(deprecated) |
| scene-reload | %0 for %1 secs, then reload and %2 for %3 secs | %0 %1 秒, 接着重复下载 | #0 下拉(dropdown)[fadeTransitions]；#1 数值(number)；#2 下拉(dropdown)[fadeTransitions]；#3 数值(number) | fadeTransitions: Fade Out（变为暗淡） (createFadeOut); Fade In（变为清晰） (createFadeIn)<br>fadeTransitions: Fade Out（变为暗淡） (createFadeOut); Fade In（变为清晰） (createFadeIn) | type=action；已弃用(deprecated) |
| scene-change3 | %1 for %2 secs, then switch to %0 and %3 for %4 secs | %1 %2 秒, 接着改变至 %0 | #0 场景(scene)；#1 下拉(dropdown)[fadeTransitions]；#2 数值(number)；#3 下拉(dropdown)[fadeTransitions]；#4 数值(number) | fadeTransitions: Fade Out（变为暗淡） (createFadeOut); Fade In（变为清晰） (createFadeIn)<br>fadeTransitions: Fade Out（变为暗淡） (createFadeOut); Fade In（变为清晰） (createFadeIn) | type=action；已弃用(deprecated) |
| scene-reload-new | %0 for %1 secs, then reload and %2 for %3 secs | %0 %1 秒, 接着重复下载 | #0 下拉(dropdown)[outTransitions]；#1 数值(number)；#2 下拉(dropdown)[inTransitions]；#3 数值(number) | outTransitions: Fade Out（变为暗淡） (createFadeOut); Blinds Out (createBlindsOut); Bubbles Out (createBubblesOut); Spotlight Out (createCircleOut); Blur Out (createPixelizeOut); Box Out (createRectangleOut)<br>inTransitions: Fade In（变为清晰） (createFadeIn); Blinds In (createBlindsIn); Bubbles In (createBubblesIn); Spotlight In (createCircleIn); Blur In (createPixelizeIn); Box In (createRectangleIn) | type=action；已弃用(deprecated) |
| scene-change-new | %1 for %2 secs, then switch to %0 and %3 for %4 secs | %1 %2 秒, 接着改变至 %0 | #0 场景(scene)；#1 下拉(dropdown)[outTransitions]；#2 数值(number)；#3 下拉(dropdown)[inTransitions]；#4 数值(number) | outTransitions: Fade Out（变为暗淡） (createFadeOut); Blinds Out (createBlindsOut); Bubbles Out (createBubblesOut); Spotlight Out (createCircleOut); Blur Out (createPixelizeOut); Box Out (createRectangleOut)<br>inTransitions: Fade In（变为清晰） (createFadeIn); Blinds In (createBlindsIn); Bubbles In (createBubblesIn); Spotlight In (createCircleIn); Blur In (createPixelizeIn); Box In (createRectangleIn) | type=action；已弃用(deprecated) |
| pause-all | %0 every actor in this scene | — | #0 下拉(dropdown)[pauseUnpause] | pauseUnpause: pause (pause); unpause (unpause) | type=action；已弃用(deprecated) |
| pause-all-group | %1 every actor in %0 | — | #0 下拉(dropdown)[supplier:actorgroups]；#1 下拉(dropdown)[pauseUnpause] | supplier:actorgroups（动态，选项由 actorgroups 决定）<br>pauseUnpause: pause (pause); unpause (unpause) | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| save-success | save succeeded | — | — | — | type=normal；隐藏(hidden) |
| save-game | save game and then... %1 | — | #0 代码块(code-block)；#1 附着积木(attached-block)[save-success] | — | type=wrapper |
| load-success | load succeeded | — | — | — | type=normal；隐藏(hidden) |
| load-game | load save file and then... %1 | — | #0 代码块(code-block)；#1 附着积木(attached-block)[load-success] | — | type=wrapper |
| saveload-success | saving/loading was successful | — | — | — | type=normal；已弃用(deprecated) |

### 2.10 text（23）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| tostring | %0 as text | 单字句 %0 | #0 任意值(anything) | — | type=normal |
| str-length | %0 length | — | #0 文本(text) | — | type=normal |
| str-combine | %0 & %1 | %0 + %1 | #0 文本(text)；#1 文本(text) | — | type=normal |
| str-trim | trim whitespace from %0 | 从 %0 修剪一切行间的空白 | #0 文本(text) | — | type=normal |
| str-emptystring | empty text | — | — | — | type=normal |
| str-space | space | — | — | — | type=normal |
| str-empty | %0 is empty | — | #0 文本(text) | — | type=normal |
| str-beforeafter | %0 comes %2 %1 | — | #0 文本(text)；#1 文本(text)；#2 下拉(dropdown)[beforeAfter] | beforeAfter: before (-1); after (1) | type=normal |
| str-char-at | character at position %1 in %0 | — | #0 文本(text)；#1 整数(int) | — | type=normal |
| str-indexof | index of %1 in %0 | %1 在 %0 内的指标 | #0 文本(text)；#1 文本(text) | — | type=normal |
| str-replace | replace %1 with %2 in %0 | 在 %0 内 以 %1 更换为 %2 | #0 文本(text)；#1 文本(text)；#2 文本(text) | — | type=normal |
| str-substring | part of %0 ( start: %1 end: %2 ) | %0 的一部分 开始 %1 , 完结 %2 | #0 文本(text)；#1 整数(int)；#2 整数(int) | — | type=normal |
| str-toupperlower | %0 in all %1 case | — | #0 文本(text)；#1 下拉(dropdown)[upperLower] | upperLower: upper (Upper); lower (Lower) | type=normal |
| str-split-space | split %0 into words | — | #0 文本(text) | — | type=normal |
| str-split | split %0 using separator %1 | — | #0 文本(text)；#1 文本(text) | — | type=normal |
| str-before | %0 comes before %1 | %0 在 %1 之前? | #0 文本(text)；#1 文本(text) | — | type=normal；已弃用(deprecated) |
| str-after | %0 comes after %1 | %0 在 %1 之后? | #0 文本(text)；#1 文本(text) | — | type=normal；已弃用(deprecated) |
| str-toupper | %0 in all upper case | %0 改为英文大字母 | #0 文本(text) | — | type=normal；已弃用(deprecated) |
| str-tolower | %0 in all lower case | %0 改为英文小字母 | #0 文本(text) | — | type=normal；已弃用(deprecated) |
| get-font-width | get width for %0 using current font | — | #0 文本(text) | — | type=normal |
| get-font-width2-new | get width for %1 using %0 | — | #0 字体(font)；#1 文本(text) | — | type=normal |
| get-font-height | get height using current font | — | — | — | type=normal |
| get-font-height2-new | get height using %0 | — | #0 字体(font) | — | type=normal |

### 2.11 attributes（62）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| create-list | create new list | — | — | — | type=normal |
| copy-list | copy of %0 | — | #0 列表(list) | — | type=normal |
| add-list | add %1 to %0 | — | #0 列表(list)；#1 任意值(anything) | — | type=action |
| insert-list | insert %2 at %1 to %0 | — | #0 列表(list)；#1 整数(int)；#2 任意值(anything) | — | type=action |
| remove-item | remove %1 from %0 | — | #0 列表(list)；#1 任意值(anything) | — | type=action |
| remove-index | remove item # %1 from %0 | — | #0 列表(list)；#1 整数(int) | — | type=action |
| replace-list | replace item # %1 with %2 in %0 | — | #0 列表(list)；#1 整数(int)；#2 任意值(anything) | — | type=action |
| clear-list | empty %0 | — | #0 列表(list) | — | type=action |
| get-item | get item # %1 from %0 | — | #0 列表(list)；#1 整数(int) | — | type=normal |
| position-of-item | get position of %1 in %0 | — | #0 列表(list)；#1 任意值(anything) | — | type=normal |
| contains-item | %0 contains %1 | — | #0 列表(list)；#1 任意值(anything) | — | type=normal |
| length-list | number of items in %0 | — | #0 列表(list) | — | type=normal |
| is-empty | %0 contains no items | — | #0 列表(list) | — | type=normal |
| for-each-item | item | — | — | — | type=normal；隐藏(hidden) |
| create-map | create new map | — | — | — | type=normal |
| copy-map | copy of %0 | — | #0 映射(map) | — | type=normal |
| set-map | set key %1 to value %2 for %0 | — | #0 映射(map)；#1 文本(text)；#2 任意值(anything) | — | type=action |
| remove-map | remove key %1 from %0 | — | #0 映射(map)；#1 文本(text) | — | type=action |
| empty-map | remove all items from %0 | — | #0 映射(map) | — | type=action |
| key-value | value of %1 for %0 | — | #0 映射(map)；#1 文本(text) | — | type=normal |
| key-exists-map | %0 has key %1 | — | #0 映射(map)；#1 文本(text) | — | type=normal |
| value-exists-map | %0 has value %1 | — | #0 映射(map)；#1 任意值(anything) | — | type=normal |
| count-map | number of items in %0 | — | #0 映射(map) | — | type=normal |
| map-is-empty | %0 is empty | — | #0 映射(map) | — | type=normal |
| tween-number | change %1 to %2 over %0 sec using %3 | — | #0 数值(number)；#1 下拉(dropdown)[supplier:var:number]；#2 数值(number)；#3 下拉(dropdown)[easing] | supplier:var:number（动态，选项由 var:number 决定）<br>easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action；含动态下拉(supplier) |
| cancel-tween-number | stop changing %0 | — | #0 下拉(dropdown)[supplier:var:number] | supplier:var:number（动态，选项由 var:number 决定） | type=action；含动态下拉(supplier) |
| value | %0 %1 | — | #0 下拉(dropdown)[supplier:var:any]；#1 下拉(dropdown)[value] | supplier:var:any（动态，选项由 var:any 决定）<br>value: has value (code=""); has no value (!) | type=normal；含动态下拉(supplier) |
| clear | clear value of %0 | 清除 %0 的数值 | #0 下拉(dropdown)[supplier:var:any] | supplier:var:any（动态，选项由 var:any 决定） | type=action；含动态下拉(supplier) |
| get-val-actor | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:actor] | supplier:var:actor（动态，选项由 var:actor 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-actor | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:actor]；#1 Actor 目标槽 | supplier:var:actor（动态，选项由 var:actor 决定） | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1；含动态下拉(supplier) |
| get-val-actortype | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:actortype] | supplier:var:actortype（动态，选项由 var:actortype 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-actortype | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:actortype]；#1 下拉(dropdown)[supplier:resource:actortype] | supplier:var:actortype（动态，选项由 var:actortype 决定）<br>supplier:resource:actortype（动态，选项由 resource:actortype 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-bool | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:boolean] | supplier:var:boolean（动态，选项由 var:boolean 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-bool | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:boolean]；#1 布尔(boolean) | supplier:var:boolean（动态，选项由 var:boolean 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-camera | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:camera] | supplier:var:camera（动态，选项由 var:camera 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-camera | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:camera]；#1 相机(camera) | supplier:var:camera（动态，选项由 var:camera 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-color | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:color] | supplier:var:color（动态，选项由 var:color 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-color | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:color]；#1 颜色(color) | supplier:var:color（动态，选项由 var:color 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-float | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:number] | supplier:var:number（动态，选项由 var:number 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-float | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:number]；#1 数值(number) | supplier:var:number（动态，选项由 var:number 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-joint | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:joint] | supplier:var:joint（动态，选项由 var:joint 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-joint | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:joint]；#1 关节(joint) | supplier:var:joint（动态，选项由 var:joint 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-region | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:region] | supplier:var:region（动态，选项由 var:region 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-region | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:region]；#1 区域(region) | supplier:var:region（动态，选项由 var:region 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-scene | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:scene] | supplier:var:scene（动态，选项由 var:scene 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-scene | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:scene]；#1 下拉(dropdown)[supplier:resource:scene] | supplier:var:scene（动态，选项由 var:scene 决定）<br>supplier:resource:scene（动态，选项由 resource:scene 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-sound | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:sound] | supplier:var:sound（动态，选项由 var:sound 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-sound | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:sound]；#1 下拉(dropdown)[supplier:resource:sound] | supplier:var:sound（动态，选项由 var:sound 决定）<br>supplier:resource:sound（动态，选项由 resource:sound 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-val-text | <0> | %0 的 数值 | #0 下拉(dropdown)[supplier:var:text] | supplier:var:text（动态，选项由 var:text 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-val-text | set <0> to %0 | 将 %0 定为 %1 | #0 下拉(dropdown)[supplier:var:text]；#1 文本(text) | supplier:var:text（动态，选项由 var:text 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| hasvalue | %0 has value | %0 已有数值? | #0 下拉(dropdown)[supplier:var:any] | supplier:var:any（动态，选项由 var:any 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| hasnovalue | %0 has no value | %0 没有数值? | #0 下拉(dropdown)[supplier:var:any] | supplier:var:any（动态，选项由 var:any 决定） | type=normal；已弃用(deprecated)；含动态下拉(supplier) |
| set-game-att-num | set game attribute (num) %0 to %1 | — | #0 文本(text)；#1 数值(number) | — | type=action；已弃用(deprecated) |
| set-game-att-text | set game attribute %0 (text) to %1 | — | #0 文本(text)；#1 文本(text) | — | type=action；已弃用(deprecated) |
| set-game-att-bool | set game attribute %0 to %1 | — | #0 文本(text)；#1 布尔(boolean) | — | type=action；已弃用(deprecated) |
| set-game-att-list | set game attribute (list) %0 to %1 | — | #0 文本(text)；#1 列表(list) | — | type=action；已弃用(deprecated) |
| get-game-att-num | value of game attribute (num) %0 | — | #0 文本(text) | — | type=normal；已弃用(deprecated) |
| get-game-att-text | value of game attribute (text) %0 | — | #0 文本(text) | — | type=normal；已弃用(deprecated) |
| get-game-att-bool | value of game attribute %0 | — | #0 文本(text) | — | type=normal；已弃用(deprecated) |
| get-game-att-list | value of game attribute (list) %0 | — | #0 文本(text) | — | type=normal；已弃用(deprecated) |
| get-item-number | get item # %1 from %0 as number | — | #0 列表(list)；#1 整数(int) | — | type=normal；已弃用(deprecated) |
| get-item-text | get item # %1 from %0 as text | — | #0 列表(list)；#1 整数(int) | — | type=normal；已弃用(deprecated) |

### 2.12 gattributes（4）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| get-game-att | value of game attribute with name %0 | — | #0 文本(text) | — | type=normal |
| set-game-att | set game attribute with name %0 to %1 | — | #0 文本(text)；#1 任意值(anything) | — | type=action |
| set-game-att-save | %1 saving for game attribute with name %0 | — | #0 文本(text)；#1 下拉(dropdown)[enableDisableTF] | enableDisableTF: enable (true); disable (false) | type=action |
| restore-game-attributes | restore game attributes | — | — | — | type=action |

### 2.13 snippet（21）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| say | trigger event %2 in behavior %1 for %0 | — | #0 Actor 目标槽；#1 行为(behavior)；#2 文本(text) | — | type=action；含 Actor 目标槽 ×1 |
| shout | trigger event %1 in all behaviors for %0 | — | #0 Actor 目标槽；#1 文本(text) | — | type=action；含 Actor 目标槽 ×1 |
| scene-say | trigger event %1 in behavior %0 for this scene | — | #0 行为(behavior)；#1 文本(text) | — | type=action |
| scene-shout | trigger event %0 in all behaviors for this scene | — | #0 文本(text) | — | type=action |
| say-this | trigger event %0 in this behavior | — | #0 代码(code) | — | type=action |
| get-attribute | for %0 , get %2 from behavior %1 | — | #0 Actor 目标槽；#1 行为(behavior)；#2 属性(attribute) | — | type=normal；含 Actor 目标槽 ×1 |
| set-attribute | for %0 , set %2 to %3 for behavior %1 | — | #0 Actor 目标槽；#1 行为(behavior)；#2 属性(attribute)；#3 任意值(anything) | — | type=action；含 Actor 目标槽 ×1 |
| scene-get-attribute | for this scene, get %1 from behavior %0 | — | #0 行为(behavior)；#1 属性(attribute) | — | type=normal |
| scene-set-attribute | for this scene, set %1 to %2 for behavior %0 | — | #0 行为(behavior)；#1 属性(attribute)；#2 任意值(anything) | — | type=action |
| is-snippet-enableda | behavior %1 is enabled for %0 | — | #0 Actor 目标槽；#1 行为(behavior) | — | type=normal；含 Actor 目标槽 ×1 |
| is-snippet-enabled | behavior %0 is enabled for this scene | — | #0 行为(behavior) | — | type=normal |
| actor-enabledisable-snippet | %1 behavior %2 for %0 | — | #0 Actor 目标槽；#1 下拉(dropdown)[enableDisable]；#2 行为(behavior) | enableDisable: enable (enable); disable (disable) | type=action；含 Actor 目标槽 ×1 |
| scene-enabledisable-snippet | %0 behavior %1 for this scene | — | #0 下拉(dropdown)[enableDisable]；#1 行为(behavior) | enableDisable: enable (enable); disable (disable) | type=action |
| disable-snippet | disable this behavior | — | — | — | type=action |
| has-snippet | %0 has behavior %1 | — | #0 Actor 目标槽；#1 行为(behavior) | — | type=normal；含 Actor 目标槽 ×1 |
| scene-has-snippet | this scene has behavior %0 | — | #0 行为(behavior) | — | type=normal |
| enable-snippet | enable behavior %1 for %0 | — | #0 Actor 目标槽；#1 文本(text) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| disable-snippet2 | disable behavior %1 for %0 | — | #0 Actor 目标槽；#1 文本(text) | — | type=action；已弃用(deprecated)；含 Actor 目标槽 ×1 |
| scene-enable-snippet | enable behavior %0 for this scene | — | #0 文本(text) | — | type=action；已弃用(deprecated) |
| scene-disable-snippet | disable behavior %0 for this scene | — | #0 文本(text) | — | type=action；已弃用(deprecated) |
| scene-snip-order | for this scene, behavior %0 , set update order to %1 , draw order to %2 | — | #0 文本(text)；#1 数值(number)；#2 数值(number) | — | type=action；已弃用(deprecated) |

### 2.14 game（16）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| show-browser | open URL %0 in browser | — | #0 文本(text) | — | type=action |
| visit-site-response | site's response | — | — | — | type=normal；隐藏(hidden) |
| visit-site | visit URL %0 and then do... %2 | — | #0 文本(text)；#1 代码块(code-block)；#2 附着积木(attached-block)[visit-site-response] | — | type=wrapper |
| visit-site-post | POST data %1 to URL %0 and then do... %3 | — | #0 文本(text)；#1 文本(text)；#2 代码块(code-block)；#3 附着积木(attached-block)[visit-site-response] | — | type=wrapper |
| set-screen-wh | set screen size to ( w: %0 h: %1 ) | — | #0 整数(int)；#1 整数(int) | — | type=action |
| screen-wh | screen %0 | — | #0 下拉(dropdown)[widthHeight] | widthHeight: width (Width); height (Height) | type=normal |
| is-fullscreen | full-screen enabled | — | — | — | type=normal |
| set-fullscreen | set full-screen enabled: %0 | — | #0 布尔(boolean) | — | type=action |
| toggle-fullscreen | toggle full-screen | — | — | — | type=action |
| set-windowscale | set game scale to %0 | — | #0 数值(number) | — | type=action |
| get-windowscale | game scale | — | — | — | type=normal |
| set-scalemode | set scale mode to %0 | — | #0 整数(int) | — | type=action |
| get-scalemode | scale mode | — | — | — | type=normal |
| scalemode | %0 | — | #0 下拉(dropdown)[scaleMode] | scaleMode: ⚠@mobile.settings.basic.scale.none (ScaleMode.NO_SCALING); ⚠@mobile.settings.basic.scale.full (ScaleMode.FULLSCREEN); ⚠@mobile.settings.basic.scale.stretch (ScaleMode.STRETCH_TO_FIT); ⚠@mobile.settings.basic.scale.scale1 (ScaleMode.SCALE_TO_FIT_LETTERBOX); ⚠@mobile.settings.basic.scale.scale2 (ScaleMode.SCALE_TO_FIT_FILL); ⚠@mobile.settings.basic.scale.scale3 (ScaleMode.SCALE_TO_FIT_FULLSCREEN) | type=normal |
| engine-scale | current scale | — | — | — | type=normal |
| curr-player-name | player's name | — | — | — | type=normal；已弃用(deprecated) |

### 2.15 drawing（42）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| draw-text | draw text %0 at ( x: %1 y: %2 ) | — | #0 任意值(anything)；#1 数值(number)；#2 数值(number) | — | type=action |
| draw-line | draw line start at: ( x: %0 y: %1 ) end at: ( x: %2 y: %3 ) | — | #0 数值(number)；#1 数值(number)；#2 数值(number)；#3 数值(number) | — | type=action |
| draw-pixel | fill pixel at: ( x: %0 y: %1 ) | — | #0 数值(number)；#1 数值(number) | — | type=action |
| draw-image-actor | draw image for %0 | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| drawfill-rect | %0 rect at ( x: %1 y: %2 ) with ( w: %3 h: %4 ) | — | #0 下拉(dropdown)[drawFill]；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 数值(number) | drawFill: draw (draw); fill (fill) | type=action |
| drawfill-roundrect | %0 round rect at ( x: %1 y: %2 ) with ( w: %3 h: %4 arc: %5 ) | — | #0 下拉(dropdown)[drawFill]；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 数值(number)；#5 数值(number) | drawFill: draw (draw); fill (fill) | type=action |
| drawfill-circle | %0 circle at center: ( x: %1 y: %2 ) with radius %3 | — | #0 下拉(dropdown)[drawFill]；#1 数值(number)；#2 数值(number)；#3 数值(number) | drawFill: draw (draw); fill (fill) | type=action |
| drawfill-poly | draw a %0 polygon | — | #0 下拉(dropdown)[drawFill2]；#1 代码块(code-block) | drawFill2: outlined (Draw); filled (Fill) | type=wrapper |
| add-to-poly | add point to polygon ( x: %0 y: %1 ) | — | #0 数值(number)；#1 数值(number) | — | type=action |
| draw-shape | draw a shape: %0 | — | #0 形状(shape)；#1 代码块(code-block) | — | type=wrapper |
| new-shape | new shape | — | — | — | type=normal |
| set-color | set fill color to %0 | 将颜色定为 %0 | #0 颜色(color) | — | type=action |
| set-font-new | set current font to %0 | — | #0 字体(font) | — | type=action |
| letter-spacing | set spacing to %1 for %0 | — | #0 字体(font)；#1 整数(int) | — | type=action |
| set-alpha | set opacity to %0% | — | #0 数值(number) | — | type=action |
| set-stroke-color | set stroke color to %0 | — | #0 颜色(color) | — | type=action |
| set-thickness | set stroke thickness to %0 | — | #0 整数(int) | — | type=action |
| draw-transtoby | move pen %0 ( x: %1 y: %2 ) | — | #0 下拉(dropdown)[transToBy]；#1 数值(number)；#2 数值(number) | transToBy: by (translate); to (moveTo) | type=action |
| to-screen-space | switch to screen space | — | — | — | type=action |
| to-local-space | switch to actor space for %0 | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| set-drawing-layer | set drawing to layer %0 : %1 | — | #0 下拉(dropdown)[layerIDs]；#1 任意值(anything) | layerIDs: ID (0); name (1) | type=action |
| set-drawing-layer-scene | set drawing to scene layer | — | — | — | type=action |
| set-drawing-layer-actor | set drawing to layer of %0 | — | #0 Actor 目标槽 | — | type=action；含 Actor 目标槽 ×1 |
| draw-rect | draw rect at ( x: %0 y: %1 ) with ( w: %2 h: %3 ) | — | #0 数值(number)；#1 数值(number)；#2 数值(number)；#3 数值(number) | — | type=action；已弃用(deprecated) |
| fill-rect | fill rect at ( x: %0 y: %1 ) with ( w: %2 h: %3 ) | — | #0 数值(number)；#1 数值(number)；#2 数值(number)；#3 数值(number) | — | type=action；已弃用(deprecated) |
| draw-roundrect | draw round rect at ( x: %0 y: %1 ) with ( w: %2 h: %3 arc: %4 ) | — | #0 数值(number)；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 数值(number) | — | type=action；已弃用(deprecated) |
| fill-roundrect | fill round rect at ( x: %0 y: %1 ) with ( w: %2 h: %3 arc: %4 ) | — | #0 数值(number)；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 数值(number) | — | type=action；已弃用(deprecated) |
| draw-circle | draw circle at center: ( x: %0 y: %1 ) with radius %2 | — | #0 数值(number)；#1 数值(number)；#2 数值(number) | — | type=action；已弃用(deprecated) |
| fill-circle | fill circle at center: ( x: %0 y: %1 ) with radius %2 | — | #0 数值(number)；#1 数值(number)；#2 数值(number) | — | type=action；已弃用(deprecated) |
| begin-drawfill-poly | begin drawing %0 polygon | — | #0 下拉(dropdown)[drawFill2] | drawFill2: outlined (Draw); filled (Fill) | type=action；已弃用(deprecated) |
| begin-draw-poly | begin drawing an outlined polygon | — | — | — | type=action；已弃用(deprecated) |
| begin-fill-poly | begin drawing a filled polygon | — | — | — | type=action；已弃用(deprecated) |
| end-poly | stop drawing polygon | — | — | — | type=action；已弃用(deprecated) |
| set-color2 | set fill color to %0 | 将颜色定为 %0 | #0 下拉(dropdown)[supplier:var:color] | supplier:var:color（动态，选项由 var:color 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| set-stroke-color2 | set stroke color to %0 | — | #0 下拉(dropdown)[supplier:var:color] | supplier:var:color（动态，选项由 var:color 决定） | type=action；已弃用(deprecated)；含动态下拉(supplier) |
| get-color | current color | — | — | — | type=normal；已弃用(deprecated) |
| get-font | current font | — | — | — | type=normal；已弃用(deprecated) |
| get-alpha | current opacity | — | — | — | type=normal；已弃用(deprecated) |
| get-blend | current blend mode | — | — | — | type=normal；已弃用(deprecated) |
| set-blend | set blend mode to %0 | — | #0 下拉(dropdown)[blend] | blend: Add (BlendMode.ADD); Alpha (BlendMode.ALPHA); Darken (BlendMode.DARKEN); Difference (BlendMode.DIFFERENCE); Erase (BlendMode.ERASE); Hardlight (BlendMode.HARDLIGHT); Invert (BlendMode.INVERT); Lighten (BlendMode.LIGHTEN); Multiply (BlendMode.MULTIPLY); Normal (BlendMode.NORMAL); Overlay (BlendMode.OVERLAY); Screen (BlendMode.SCREEN); Subtract (BlendMode.SUBTRACT) | type=action；已弃用(deprecated) |
| translate | move pen by ( x: %0 y: %1 ) | — | #0 数值(number)；#1 数值(number) | — | type=action；已弃用(deprecated) |
| translate-to | move pen to ( x: %0 y: %1 ) | — | #0 数值(number)；#1 数值(number) | — | type=action；已弃用(deprecated) |

### 2.16 image（47）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| image-autoscale | %0 image api auto-scaling | — | #0 下拉(dropdown)[enableDisableTF] | enableDisableTF: enable (true); disable (false) | type=action |
| image-create | blank image with ( w: %0 h: %1 ) | — | #0 整数(int)；#1 整数(int) | — | type=normal |
| image-copy | copy of %0 | — | #0 图片(image) | — | type=normal |
| image-subimage | part of %0 ( x: %1 y: %2 w: %3 h: %4 ) | — | #0 图片(image)；#1 整数(int)；#2 整数(int)；#3 整数(int)；#4 整数(int) | — | type=normal |
| image-resize | copy of %0 at ( w: %1% h: %2% ) using %3 | — | #0 图片(image)；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[scaleMethod] | scaleMethod: smoothing (true); no smoothing (false) | type=normal |
| image-screen | current screen as image | — | — | — | type=normal |
| image-actor | image from %0 | — | #0 Actor 目标槽 | — | type=normal；含 Actor 目标槽 ×1 |
| image-file | image from file: %0 | — | #0 文本(text) | — | type=normal |
| image-url-image | the image | — | — | — | type=normal；隐藏(hidden) |
| image-url | load image from URL: %0 and then do... %2 | — | #0 文本(text)；#1 代码块(code-block)；#2 附着积木(attached-block)[image-url-image] | — | type=wrapper |
| image-to-text | %0 as text | — | #0 图片(image) | — | type=normal |
| image-from-text | %0 as image | — | #0 文本(text) | — | type=normal |
| image-draw | draw %0 onto %1 at ( x: %2 y: %3 ) using %4 | — | #0 图片(image)；#1 图片(image)；#2 整数(int)；#3 整数(int)；#4 下拉(dropdown)[blend] | blend: Add (BlendMode.ADD); Alpha (BlendMode.ALPHA); Darken (BlendMode.DARKEN); Difference (BlendMode.DIFFERENCE); Erase (BlendMode.ERASE); Hardlight (BlendMode.HARDLIGHT); Invert (BlendMode.INVERT); Lighten (BlendMode.LIGHTEN); Multiply (BlendMode.MULTIPLY); Normal (BlendMode.NORMAL); Overlay (BlendMode.OVERLAY); Screen (BlendMode.SCREEN); Subtract (BlendMode.SUBTRACT) | type=action |
| image-draw-text | draw %1 on %0 at ( x: %2 y: %3 ) using %4 | — | #0 图片(image)；#1 文本(text)；#2 整数(int)；#3 整数(int)；#4 字体(font) | — | type=action |
| image-fill | fill %0 with %1 | — | #0 图片(image)；#1 颜色(color) | — | type=action |
| rgb-to-color | ( red: %0 green: %1 blue: %2 ) as color | — | #0 整数(int)；#1 整数(int)；#2 整数(int) | — | type=normal |
| image-clear | clear %0 at ( x: %1 y: %2 w: %3 h: %4 ) | — | #0 图片(image)；#1 整数(int)；#2 整数(int)；#3 整数(int)；#4 整数(int) | — | type=action |
| image-clear-all | clear %0 | — | #0 图片(image) | — | type=action |
| image-mask | %0 %1 using %2 at ( x: %3 y: %4 ) | — | #0 下拉(dropdown)[mask]；#1 图片(image)；#2 图片(image)；#3 整数(int)；#4 整数(int) | mask: clear (clearImageUsingMask); retain (retainImageUsingMask) | type=action |
| image-filter | apply effect %1 to %0 | — | #0 图片(image)；#1 滤镜(filter) | — | type=action |
| image-flip | apply %0 flip to %1 | — | #0 下拉(dropdown)[horizVert]；#1 图片(image) | horizVert: horizontal (Horizontal); vertical (Vertical) | type=action |
| image-swap | swap %1 with %2 for %0 | — | #0 图片(image)；#1 颜色(color)；#2 颜色(color) | — | type=action |
| image-wrapper | batch draw on %0 | — | #0 图片(image)；#1 代码块(code-block) | — | type=wrapper |
| image-set-px | set pixel at ( x: %1 y: %2 ) to %3 for %0 | — | #0 图片(image)；#1 整数(int)；#2 整数(int)；#3 颜色(color) | — | type=action |
| image-get-px | get pixel at ( x: %1 y: %2 ) for %0 | — | #0 图片(image)；#1 整数(int)；#2 整数(int) | — | type=normal |
| image-inst-create | instance of %0 | — | #0 图片(image) | — | type=normal |
| image-subimage-inst | instance of part of %0 ( x: %1 y: %2 w: %3 h: %4 ) | — | #0 图片(image)；#1 整数(int)；#2 整数(int)；#3 整数(int)；#4 整数(int) | — | type=normal |
| image-inst-actor | attach %0 to %1 at ( x: %2 y: %3 ) at %4 | — | #0 图片实例(image-instance)；#1 Actor 目标槽；#2 整数(int)；#3 整数(int)；#4 下拉(dropdown)[layersFrontBack] | layersFrontBack: Front (1); Back (2) | type=action；含 Actor 目标槽 ×1 |
| image-inst-layer2 | attach %0 to layer %1 : %2 at ( x: %3 y: %4 ) at %5 | — | #0 图片实例(image-instance)；#1 下拉(dropdown)[layerIDs]；#2 任意值(anything)；#3 整数(int)；#4 整数(int)；#5 下拉(dropdown)[layersFrontBack] | layerIDs: ID (0); name (1)<br>layersFrontBack: Front (1); Back (2) | type=action |
| image-inst-hud | attach %0 to screen at ( x: %1 y: %2 ) | — | #0 图片实例(image-instance)；#1 整数(int)；#2 整数(int) | — | type=action |
| image-inst-remove | remove %0 from parent | — | #0 图片实例(image-instance) | — | type=action |
| image-set-z | set z-order for %0 to %1 | — | #0 图片实例(image-instance)；#1 整数(int) | — | type=action |
| image-set-z-friendly | send %1 %0 | — | #0 下拉(dropdown)[setZ]；#1 图片实例(image-instance) | setZ: back a layer (bringImageBack); forward a layer (bringImageForward); to back (bringImageToBack); to front (bringImageToFront) | type=action |
| image-get-z | z-order for %0 | — | #0 图片实例(image-instance) | — | type=normal |
| image-set-props0 | set %0 to %2 for %1 | — | #0 下拉(dropdown)[imageProps0]；#1 图片实例(image-instance)；#2 数值(number) | imageProps0: x (setX); y (setY) | type=action |
| image-set-props1 | set %1 to %2 degrees for %0 | — | #0 图片实例(image-instance)；#1 下拉(dropdown)[imageProps1]；#2 数值(number) | imageProps1: direction (rotation) | type=action |
| image-set-props2 | set %1 to %2% for %0 | — | #0 图片实例(image-instance)；#1 下拉(dropdown)[imageProps2]；#2 数值(number) | imageProps2: width (scaleX); height (scaleY); opacity (alpha) | type=action |
| image-origin | set origin to ( x: %1 y: %2 ) for %0 | — | #0 图片实例(image-instance)；#1 数值(number)；#2 数值(number) | — | type=action |
| image-get-props | get %1 for %0 | — | #0 图片实例(image-instance)；#1 下拉(dropdown)[imageProps3] | imageProps3: x (x/Engine.SCALE); y (y/Engine.SCALE); direction (rotation); width (width/Engine.SCALE); height (height/Engine.SCALE); width (in %) (scaleX*100); height (in %) (scaleY*100); opacity (alpha) | type=normal |
| image-tween-slide | slide %1 %0 ( x: %2 y: %3 ) over %4 sec using %5 | — | #0 下拉(dropdown)[byTo]；#1 图片实例(image-instance)；#2 数值(number)；#3 数值(number)；#4 数值(number)；#5 下拉(dropdown)[easing] | byTo: by (By); to (To)<br>easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action |
| image-tween-spin | spin %1 %0 %2 degrees over %3 sec using %4 | — | #0 下拉(dropdown)[byTo]；#1 图片实例(image-instance)；#2 数值(number)；#3 数值(number)；#4 下拉(dropdown)[easing] | byTo: by (By); to (To)<br>easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action |
| image-tween-fade | fade %0 to %1% over %2 sec using %3 | — | #0 图片实例(image-instance)；#1 数值(number)；#2 数值(number)；#3 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action |
| image-tween-scale | grow %0 to ( w: %1% h: %2% ) over %3 sec using %4 | — | #0 图片实例(image-instance)；#1 数值(number)；#2 数值(number)；#3 数值(number)；#4 下拉(dropdown)[easing] | easing: None（没有） (Easing.linear); Back In（Back 入来） (Easing.backIn); Back In/Out（Back 入来/出外） (Easing.backInOut); Back Out（Back 出外） (Easing.backOut); Bounce In（Bounce跳跃 入来） (Easing.elasticIn); Bounce In/Out（Bounce跳跃 入来/出外） (Easing.elasticInOut); Bounce Out（Bounce跳跃 出外） (Easing.elasticOut); Normal In（Normal 入来） (Easing.quadIn); Normal In/Out（Normal 入来/出外） (Easing.quadInOut); Normal Out（Normal 出外） (Easing.quadOut); Strong In（Strong 入来） (Easing.expoIn); Strong In/Out（Strong 入来/出外） (Easing.expoInOut); Strong Out（Strong 出外） (Easing.expoOut) | type=action |
| image-blend | set blend mode for %0 to %1 | — | #0 图片实例(image-instance)；#1 下拉(dropdown)[blend] | blend: Add (BlendMode.ADD); Alpha (BlendMode.ALPHA); Darken (BlendMode.DARKEN); Difference (BlendMode.DIFFERENCE); Erase (BlendMode.ERASE); Hardlight (BlendMode.HARDLIGHT); Invert (BlendMode.INVERT); Lighten (BlendMode.LIGHTEN); Multiply (BlendMode.MULTIPLY); Normal (BlendMode.NORMAL); Overlay (BlendMode.OVERLAY); Screen (BlendMode.SCREEN); Subtract (BlendMode.SUBTRACT) | type=action |
| image-apply-filter | apply effect %1 to %0 | — | #0 图片实例(image-instance)；#1 滤镜(filter) | — | type=action |
| image-clear-filter | remove all effects from %0 | — | #0 图片实例(image-instance) | — | type=action |
| image-inst-layer | attach %0 to layer ID %1 at ( x: %2 y: %3 ) at %4 | — | #0 图片实例(image-instance)；#1 整数(int)；#2 整数(int)；#3 整数(int)；#4 下拉(dropdown)[layersFrontBack] | layersFrontBack: Front (1); Back (2) | type=action；已弃用(deprecated) |

### 2.17 sound（20）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| play-sound4 | %0 %1 | — | #0 下拉(dropdown)[playLoop]；#1 声音(sound) | playLoop: play (play); loop (loop) | type=action |
| stop-sounds | stop all sounds | 停止所有声响 | — | — | type=action |
| set-volume | set volume to %0% | 将音量定为 %0 | #0 数值(number) | — | type=action |
| fade-sounds | %0 over %1 secs | — | #0 下拉(dropdown)[fadeInOut]；#1 数值(number) | fadeInOut: fade in (fadeIn); fade out (fadeOut) | type=action |
| fade-sounds-percent | fade to %1% over %0 secs | — | #0 数值(number)；#1 数值(number) | — | type=action |
| play-sound-channel | %0 %1 on channel %2 | — | #0 下拉(dropdown)[playLoop]；#1 声音(sound)；#2 整数(int) | playLoop: play (play); loop (loop) | type=action |
| control-sound-channel | %0 sound on channel %1 | — | #0 下拉(dropdown)[soundPlayback]；#1 整数(int) | soundPlayback: stop (stop); pause (pause); resume (resume) | type=action |
| set-volume-channel | set volume to %0% for channel %1 | — | #0 数值(number)；#1 整数(int) | — | type=action |
| fade-sound-channel | %0 sound on channel %1 over %2 secs | — | #0 下拉(dropdown)[fadeInOut]；#1 整数(int)；#2 数值(number) | fadeInOut: fade in (fadeIn); fade out (fadeOut) | type=action |
| fade-sound-channel-percent | fade sound to %2% on channel %0 over %1 secs | — | #0 整数(int)；#1 数值(number)；#2 数值(number) | — | type=action |
| set-panning-channel | set panning to %0% for channel %1 | — | #0 数值(number)；#1 整数(int) | — | type=action |
| get-position-channel | get position for channel %0 | — | #0 整数(int) | — | type=normal |
| set-position-channel | set position for channel %0 to %1 | — | #0 整数(int)；#1 整数(int) | — | type=action |
| get-length-channel | get length for channel %0 | — | #0 整数(int) | — | type=normal |
| get-length-sound | get length for %0 | — | #0 声音(sound) | — | type=normal |
| text-to-sound | sound with name %0 | — | #0 文本(text) | — | type=normal |
| play-sound3 | play %0 | 弹奏声响 %0 | #0 声音(sound) | — | type=action；已弃用(deprecated) |
| loop-sound3 | loop %0 | 循环声响 %0 | #0 声音(sound) | — | type=action；已弃用(deprecated) |
| fade-out | fade out over %0 secs | 变为暗淡 %0 %1 秒 | #0 数值(number) | — | type=action；已弃用(deprecated) |
| fade-in | fade in over %0 secs | 变为清晰 %0 %1 秒 | #0 数值(number) | — | type=action；已弃用(deprecated) |

### 2.18 collision（26）

| 积木 Tag | 英文名 | 中文名 | 参数槽 | 下拉选项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| collision-top | the top of %1 %0 | — | #0 下拉(dropdown)[collisionHit]；#1 下拉(dropdown)[collisionActors] | collisionHit: was hit (code=""); wasn't hit (!)<br>collisionActors: actor 1 (this); actor 2 (other) | type=normal |
| collision-left | the left side of %1 %0 | — | #0 下拉(dropdown)[collisionHit]；#1 下拉(dropdown)[collisionActors] | collisionHit: was hit (code=""); wasn't hit (!)<br>collisionActors: actor 1 (this); actor 2 (other) | type=normal |
| collision-bottom | the bottom of %1 %0 | — | #0 下拉(dropdown)[collisionHit]；#1 下拉(dropdown)[collisionActors] | collisionHit: was hit (code=""); wasn't hit (!)<br>collisionActors: actor 1 (this); actor 2 (other) | type=normal |
| collision-right | the right side of %1 %0 | — | #0 下拉(dropdown)[collisionHit]；#1 下拉(dropdown)[collisionActors] | collisionHit: was hit (code=""); wasn't hit (!)<br>collisionActors: actor 1 (this); actor 2 (other) | type=normal |
| collision-shape-group2 | group for %0's colliding shape | — | #0 下拉(dropdown)[collisionActors] | collisionActors: actor 1 (this); actor 2 (other) | type=normal |
| collision-type2 | %1 %0 %2 | — | #0 下拉(dropdown)[collisionHitActive]；#1 下拉(dropdown)[collisionActors]；#2 下拉(dropdown)[collisionType] | collisionHitActive: hit (code=""); didn't hit (!)<br>collisionActors: actor 1 (this); actor 2 (other)<br>collisionType: an actor (Actor); terrain (Terrain); a tile (Tile); a sensor (Sensor) | type=normal |
| collision-xynxy | %0 of collision | — | #0 下拉(dropdown)[collisionPoints] | collisionPoints: x (x); y (y); x-normal (normalX); y-normal (normalY) | type=normal |
| tile-data-for-collision | data for collided tile | — | — | — | type=normal |
| tile-position-for-collision | get %0 coordinate of collided tile | — | #0 下拉(dropdown)[columnRow] | columnRow: column (x) (0); row (y) (1) | type=normal |
| collision-type | this actor %0 %1 | — | #0 下拉(dropdown)[collisionHitActive]；#1 下拉(dropdown)[collisionType] | collisionHitActive: hit (code=""); didn't hit (!)<br>collisionType: an actor (Actor); terrain (Terrain); a tile (Tile); a sensor (Sensor) | type=normal；已弃用(deprecated) |
| collision-actor | this actor %0 an actor | — | #0 下拉(dropdown)[collisionHitActive] | collisionHitActive: hit (code=""); didn't hit (!) | type=normal；已弃用(deprecated)；英文帮助键冲突 |
| collision-terrain | this actor %0 terrain | — | #0 下拉(dropdown)[collisionHitActive] | collisionHitActive: hit (code=""); didn't hit (!) | type=normal；已弃用(deprecated)；英文帮助缺失 |
| collision-tile | %1 %0 a tile | — | #0 下拉(dropdown)[collisionHitActive] | collisionHitActive: hit (code=""); didn't hit (!) | type=normal；已弃用(deprecated) |
| collision-sensor | this actor %0 a sensor | — | #0 下拉(dropdown)[collisionHitActive] | collisionHitActive: hit (code=""); didn't hit (!) | type=normal；已弃用(deprecated) |
| collision-shape-group-me | group for this actor's colliding shape | — | — | — | type=normal；已弃用(deprecated) |
| collision-shape-group | group for colliding shape | — | — | — | type=normal；已弃用(deprecated) |
| collision-actor1 | first actor of collision | — | — | — | type=normal；已弃用(deprecated) |
| collision-actor2 | second actor of collision | — | — | — | type=normal；已弃用(deprecated) |
| collision-isthisAB | this actor is the %0 actor | — | #0 下拉(dropdown)[firstSecondAB] | firstSecondAB: first (A); second (B) | type=normal；已弃用(deprecated) |
| collision-isthis1 | this actor is the first actor | — | — | — | type=normal；已弃用(deprecated) |
| collision-isthis2 | this actor is the second actor | — | — | — | type=normal；已弃用(deprecated) |
| collision-actorAB | %0 actor of collision | — | #0 下拉(dropdown)[firstSecondAB] | firstSecondAB: first (A); second (B) | type=normal；已弃用(deprecated) |
| collision-x | x of collision | — | — | — | type=normal；已弃用(deprecated) |
| collision-y | y of collision | — | — | — | type=normal；已弃用(deprecated) |
| collision-nx | x-normal of collision | — | — | — | type=normal；已弃用(deprecated) |
| collision-ny | y-normal of collision | — | — | — | type=normal；已弃用(deprecated) |

## 3. Palette 分类索引

来源：`palette.xml`。`blocklist` 是运行时按属性/扩展动态填入的占位，不在静态 tag 位置计数内；`header` 是分区内的小标题。

### 3.1 分类总览

| 分类 id | 英文名 | 中文名 | color | 分区数 | block tag 数 | block 条目数 | 动态 blocklist |
| --- | --- | --- | --- | --- | --- | --- | --- |
| flow | Flow | 逻辑 | yellow | 5 | 42 | 31 | — |
| actors | Actors | 演员 | blue | 6 | 80 | 76 | — |
| scenes | Scenes | 景象 | red | 6 | 87 | 86 | — |
| numbers-text | Numbers & Text | 数值 | lime | 3 | 40 | 33 | — |
| attributes | Attributes | 变数 | blue | 5 | 30 | 28 | attribute-getters、attribute-setters |
| game-attributes | Game Attributes | — | purple | 3 | 4 | 4 | game-attribute-getters、game-attribute-setters |
| user-input | User Input | 控制 | green | 3 | 17 | 17 | — |
| behaviors | Behaviors | — | red | 3 | 16 | 16 | — |
| game | Game | — | red | 5 | 15 | 15 | — |
| drawing | Drawing | 绘制 | cyan | 3 | 28 | 28 | — |
| images | Images | — | cyan | 3 | 45 | 44 | — |
| sounds | Sounds | 声响 | red | 1 | 16 | 16 | — |
| collisions | Collisions | 相撞 | green | 2 | 10 | 10 | — |
| custom | Custom | — | green | 1 | 1 | 1 | custom-blocks |
| extensions | Extensions | — | gray | 1 | 0 | 0 | extension-blocks |

### 3.2 分区与积木 tag

| 分类 id | 分区 id | 分区英文名 | 分区中文名 | 积木 tag 数 | 分组 headers（EN） | 积木 tag 列表 | 其他控件 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| flow | flow.conditions | Conditions | — | 16 | Conditionals<br>Booleans<br>Comparisons<br>Conversion<br>Stop | `if`<br>`else`<br>`else-if`<br>`and`<br>`or`<br>`not`<br>`true`<br>`false`<br>`eq`<br>`noteq`<br>`less`<br>`lesseq`<br>`more`<br>`moreeq`<br>`as-boolean`<br>`stop` | — |
| flow | flow.loops | Loops | — | 5 | Definite Loops<br>Indefinite Loops<br>Branching | `repeat`<br>`while`<br>`repeatu`<br>`break`<br>`continue` | — |
| flow | flow.time | Time | — | 3 | Delayed<br>Periodic | `dolater`<br>`periodic`<br>`cancel` | — |
| flow | flow.debug | Debug | — | 5 | Print to Console<br>Commenting<br>Drawing | `print`<br>`comment-short`<br>`comment-long`<br>`comment-wrapper`<br>`debug-draw` | — |
| flow | flow.advanced | Advanced | — | 13 | Code<br>Constants<br>Platforms<br>Memory Management | `code-short`<br>`custom-code`<br>`code-long`<br>`game-url`<br>`language`<br>`stepsize`<br>`null`<br>`is-platform`<br>`is-device2`<br>`do-on-platform`<br>`exit-game`<br>`load-unload-atlas`<br>`atlas-loaded` | — |
| actors | actors.position | Position | 方位 | 7 | Position<br>Direction | `get-xy`<br>`set-xy`<br>`isonscreen`<br>`getdir`<br>`setangle`<br>`rotate`<br>`rotate2` | — |
| actors | actors.motion | Motion | 移动 | 12 | Speed<br>Force<br>Turning Speed<br>Physics | `get-dxy`<br>`set-dxy`<br>`setvel`<br>`push-shove`<br>`push-shove2`<br>`twist`<br>`getangvel`<br>`setav`<br>`toggle-grav`<br>`toggle-rot`<br>`set-fric-bounce`<br>`get-fric-bounce` | — |
| actors | actors.properties | Properties | 特性 | 25 | Alive / Dead<br>Size<br>Groups / Types<br>Performance<br>Collision Shapes<br>Properties | `die`<br>`isalive`<br>`kill-leave-screen`<br>`get-wh`<br>`getatype`<br>`getgroup`<br>`pick-type`<br>`pick-group`<br>`pick-type-by-name`<br>`group-setresponse`<br>`ignore-screen-tolerance2`<br>`bullet-mode2`<br>`addshape-rectangle`<br>`addshape-circle`<br>`addshape-polygon`<br>`addshape-vertex`<br>`foreach-shape`<br>`shape-sensorsolid2`<br>`shape-destroy2`<br>`shape-scale2`<br>`shape-group`<br>`shape-setgroup`<br>`shape-last-added`<br>`actor-set-prop`<br>`actor-get-prop` | — |
| actors | actors.draw | Draw | — | 21 | Animation<br>Layer (Z-Order)<br>Drawing<br>Anchoring | `getanim`<br>`setanim`<br>`is-anim`<br>`set-frame`<br>`get-frame`<br>`get-num-frames`<br>`get-frame-duration`<br>`set-frame-duration`<br>`getlayer`<br>`getlayername`<br>`setlayer2`<br>`backforward`<br>`movewithinlayer`<br>`zindex`<br>`setzindex`<br>`actorswithinlayer2`<br>`toggle-image`<br>`set-opacity`<br>`get-opacity`<br>`anchor-screen`<br>`unanchor-screen` | — |
| actors | actors.tweening | Tweening | — | 5 | Slide<br>Spin<br>Fade<br>Scale | `moveToBy`<br>`spinToBy`<br>`fadeInOut`<br>`fadeTo`<br>`scaleTo` | — |
| actors | actors.effects | Effects | — | 10 | Blend Modes<br>Add / Remove<br>Effects | `set-blend-actor`<br>`apply-filter`<br>`clear-filter`<br>`filter-tint`<br>`filter-hsb`<br>`filter-sat`<br>`filter-bright`<br>`filter-grayscale`<br>`filter-negative`<br>`filter-sepia` | — |
| scenes | scenes.actors | Actors | 物体 | 7 | Create Actor<br>Get Actor | `create-actor3`<br>`create-actor-on-layer`<br>`actor`<br>`actors-on-screen`<br>`actors-in-region`<br>`actors-of-type3`<br>`actors-in-group` | — |
| scenes | scenes.game-flow | Game Flow | 转接 | 9 | Transitions<br>Post-Transition<br>Pausing | `scene-change-color`<br>`scene-change-through`<br>`scene-reload-color`<br>`scene-reload-through`<br>`scenebyname`<br>`is-transitioning`<br>`create-actor3-next`<br>`pause-unpause`<br>`is-paused` | — |
| scenes | scenes.regions | Regions | — | 12 | Get Region<br>Create<br>Delete<br>Move<br>Resize<br>Properties | `region`<br>`is-in-region`<br>`create-region`<br>`create-circular-region`<br>`delete-region`<br>`move-region`<br>`follow-region`<br>`reset-region`<br>`resize-region1`<br>`resize-region2`<br>`get-region-pos`<br>`get-region-size` | — |
| scenes | scenes.world | World | — | 14 | Gravity<br>Properties<br>Tiles | `grav-xy`<br>`setgrav`<br>`scene-wh`<br>`scenename`<br>`tile-wh`<br>`tile-coord-at`<br>`set-tile-at2`<br>`tile-exists-at2`<br>`tileID-at2`<br>`tileCollisionAt2`<br>`tileColID-at2`<br>`tilesetID-at2`<br>`remove-tile-at2`<br>`tile-data-at2` | — |
| scenes | scenes.view | View | 视察 | 25 | Screen<br>Camera<br>Effects<br>Color Background<br>Layer Properties<br>Add / Remove Layers<br>Layer Order<br>Offscreen Bounds | `screen-xy`<br>`screen-wh`<br>`safe-area-insets`<br>`camera-move`<br>`camera-follow`<br>`shake-start`<br>`shake-stop`<br>`set-color-bg`<br>`set-grad-bg`<br>`layer-exists`<br>`set-bg-speed`<br>`set-layer-scrollfactor`<br>`showhide-layer2`<br>`fadeTo-layer2`<br>`layer-alpha`<br>`set-blend-layer2`<br>`set-bg-image`<br>`create-tile-layer`<br>`create-bglayer-from-bg`<br>`create-bglayer-from-image`<br>`remove-layer`<br>`set-layer-order`<br>`get-layer-order`<br>`numlayers`<br>`offscreen` | — |
| scenes | scenes.shaders | Shaders | — | 20 | Shaders<br>Properties<br>Color Shaders<br>Filter Shaders<br>Effect Shaders | `shader-apply`<br>`shader-clear`<br>`shader-hud`<br>`shader-combine`<br>`shader-combine3`<br>`shader-combine4`<br>`shader-file`<br>`shader-text`<br>`shader-set`<br>`shader-tween`<br>`shader-time`<br>`shader-hue`<br>`shader-csb`<br>`shader-tint`<br>`shader-filters`<br>`shader-blur`<br>`shader-sharpen`<br>`shader-bloom`<br>`shader-grain`<br>`shader-scanline` | — |
| numbers-text | numbers-text.math | Math | 数算 | 14 | Arithmetic<br>Random Numbers<br>Increment / Decrement<br>Operations<br>Conversion | `plus`<br>`minus`<br>`times`<br>`div`<br>`neg`<br>`mod`<br>`randint`<br>`randomfloat`<br>`random`<br>`incdec`<br>`abs`<br>`minmax`<br>`roundnew`<br>`as-number` | — |
| numbers-text | numbers-text.trig-exponents | Trig / Exponents | 三角数/指数 | 8 | Conversion<br>Constants<br>Trig Functions<br>Exponents | `to-degreesradians`<br>`pi`<br>`e`<br>`trig-master`<br>`atan2`<br>`sqrt`<br>`pow`<br>`lnexp` | — |
| numbers-text | numbers-text.text | Text | — | 18 | Conversion<br>Constants<br>Operations<br>Comparison<br>Find / Replace<br>Case<br>Split<br>Fonts | `tostring`<br>`str-emptystring`<br>`str-space`<br>`str-length`<br>`str-combine`<br>`str-trim`<br>`eq`<br>`str-empty`<br>`str-beforeafter`<br>`str-char-at`<br>`str-indexof`<br>`str-replace`<br>`str-substring`<br>`str-toupperlower`<br>`str-split-space`<br>`str-split`<br>`get-font-width2-new`<br>`get-font-height2-new` | — |
| attributes | attributes.getters | Getters | — | 0 | — | — | button:⚠@sb.var.add；blocklist:attribute-getters |
| attributes | attributes.setters | Setters | — | 0 | — | — | button:⚠@sb.var.add；blocklist:attribute-setters |
| attributes | attributes.lists | Lists | — | 14 | Create<br>Add / Insert<br>Remove / Replace<br>Access | `create-list`<br>`copy-list`<br>`add-list`<br>`insert-list`<br>`remove-item`<br>`remove-index`<br>`replace-list`<br>`clear-list`<br>`get-item`<br>`position-of-item`<br>`contains-item`<br>`length-list`<br>`is-empty`<br>`for-each` | button:⚠@sb.var.addlist |
| attributes | attributes.maps | Maps | — | 12 | Create<br>Modify<br>Access | `create-map`<br>`copy-map`<br>`set-map`<br>`remove-map`<br>`empty-map`<br>`key-value`<br>`key-exists-map`<br>`value-exists-map`<br>`count-map`<br>`map-is-empty`<br>`map-as-list`<br>`for-each-map` | button:⚠@sb.var.addmap |
| attributes | attributes.functions | Functions | — | 4 | Operations | `tween-number`<br>`cancel-tween-number`<br>`value`<br>`clear` | — |
| game-attributes | game-attributes.getters | Getters | — | 1 | ⚠@att.getset | `get-game-att` | button:⚠@att.new；button:⚠@att.show；blocklist:game-attribute-getters |
| game-attributes | game-attributes.setters | Setters | — | 1 | ⚠@att.getset | `set-game-att` | button:⚠@att.new；button:⚠@att.show；blocklist:game-attribute-setters |
| game-attributes | game-attributes.operations | Operations | — | 2 | ⚠@att.ops | `set-game-att-save`<br>`restore-game-attributes` | — |
| user-input | user-input.keyboard-mouse | Keyboard & Mouse | — | 8 | Keyboard<br>Mouse / Touch | `keystate`<br>`is-special-down`<br>`simulate-key`<br>`keycode`<br>`mousestate`<br>`amousestate`<br>`mousexy`<br>`mousedisp` | — |
| user-input | user-input.gamepad | Gamepad | — | 7 | Gamepad | `map-gamepad-control`<br>`unmap-gamepad-button`<br>`unmap-gamepad-control`<br>`set-gamepad-sensitivity`<br>`get-button-pressure`<br>`save-gamepad-config`<br>`load-gamepad-config` | — |
| user-input | user-input.mobile | Mobile-Only | — | 2 | Accelerometer<br>Gestures | `accelerometer`<br>`swipe-detect` | — |
| behaviors | behaviors.triggers | Triggers | — | 5 | For Actor<br>For Scene<br>In This Behavior | `say`<br>`shout`<br>`scene-say`<br>`scene-shout`<br>`say-this` | — |
| behaviors | behaviors.attributes | Attributes | — | 4 | For Actor<br>For Scene | `get-attribute`<br>`set-attribute`<br>`scene-get-attribute`<br>`scene-set-attribute` | — |
| behaviors | behaviors.state | State | — | 7 | Is Enabled?<br>Enable / Disable<br>Has Behavior? | `is-snippet-enableda`<br>`is-snippet-enabled`<br>`actor-enabledisable-snippet`<br>`scene-enabledisable-snippet`<br>`disable-snippet`<br>`has-snippet`<br>`scene-has-snippet` | — |
| game | game.web | Web | — | 3 | Web Browser<br>HTTP Requests | `show-browser`<br>`visit-site`<br>`visit-site-post` | — |
| game | game.saving | Saving | — | 2 | Actions | `save-game`<br>`load-game` | — |
| game | game.screen | Screen | — | 10 | Screen Size<br>Window Size<br>Scale Mode | `set-screen-wh`<br>`screen-wh`<br>`set-fullscreen`<br>`is-fullscreen`<br>`set-windowscale`<br>`get-windowscale`<br>`set-scalemode`<br>`get-scalemode`<br>`scalemode`<br>`engine-scale` | — |
| game | game.mobile | Mobile | — | 0 | — | — | — |
| game | game.flash | Flash | — | 0 | — | — | — |
| drawing | drawing.drawing | Drawing | — | 11 | Basic<br>Actor Drawing<br>Rectangles<br>Circles<br>Polygons | `draw-text`<br>`draw-line`<br>`draw-pixel`<br>`draw-shape`<br>`new-shape`<br>`draw-image-actor`<br>`drawfill-rect`<br>`drawfill-roundrect`<br>`drawfill-circle`<br>`drawfill-poly`<br>`add-to-poly` | — |
| drawing | drawing.styles | Styles | — | 11 | Color and Font<br>Opacity<br>Stroke<br>Font Width<br>Font Height | `rgb-to-color`<br>`set-color`<br>`set-font-new`<br>`letter-spacing`<br>`set-alpha`<br>`set-stroke-color`<br>`set-thickness`<br>`get-font-width`<br>`get-font-width2-new`<br>`get-font-height`<br>`get-font-height2-new` | — |
| drawing | drawing.transforms | Transforms | — | 6 | Transforms<br>Space Conversion<br>Drawing Layer | `draw-transtoby`<br>`to-screen-space`<br>`to-local-space`<br>`set-drawing-layer`<br>`set-drawing-layer-scene`<br>`set-drawing-layer-actor` | — |
| images | images.images | Images | — | 11 | Image API settings<br>Create Images<br>From the Game<br>From External Sources<br>Convert Images | `image-autoscale`<br>`image-create`<br>`image-copy`<br>`image-subimage`<br>`image-resize`<br>`image-screen`<br>`image-actor`<br>`image-file`<br>`image-url`<br>`image-to-text`<br>`image-from-text` | — |
| images | images.change-images | Change Images | — | 13 | Draw on Image<br>Clear Image<br>Transform Image<br>Pixel Operations | `image-draw`<br>`image-draw-text`<br>`image-fill`<br>`rgb-to-color`<br>`image-clear`<br>`image-clear-all`<br>`image-mask`<br>`image-filter`<br>`image-flip`<br>`image-swap`<br>`image-wrapper`<br>`image-set-px`<br>`image-get-px` | — |
| images | images.show-images | Show Images | — | 21 | Display Images<br>Z-Order<br>Properties<br>Tweening<br>Transforms | `image-inst-create`<br>`image-subimage-inst`<br>`image-inst-actor`<br>`image-inst-layer2`<br>`image-inst-hud`<br>`image-inst-remove`<br>`image-set-z`<br>`image-set-z-friendly`<br>`image-get-z`<br>`image-set-props0`<br>`image-set-props1`<br>`image-set-props2`<br>`image-origin`<br>`image-get-props`<br>`image-tween-slide`<br>`image-tween-spin`<br>`image-tween-fade`<br>`image-tween-scale`<br>`image-blend`<br>`image-apply-filter`<br>`image-clear-filter` | — |
| sounds | sounds.sound | Sounds | — | 16 | Playback<br>Volume<br>Channels<br>Sounds | `play-sound4`<br>`stop-sounds`<br>`set-volume`<br>`fade-sounds`<br>`fade-sounds-percent`<br>`play-sound-channel`<br>`control-sound-channel`<br>`set-volume-channel`<br>`fade-sound-channel`<br>`fade-sound-channel-percent`<br>`set-panning-channel`<br>`set-position-channel`<br>`get-position-channel`<br>`get-length-channel`<br>`get-length-sound`<br>`text-to-sound` | — |
| collisions | collisions.basic | Basic | — | 6 | Collision Side<br>Collision Details | `collision-top`<br>`collision-left`<br>`collision-bottom`<br>`collision-right`<br>`collision-shape-group2`<br>`collision-type2` | — |
| collisions | collisions.collision-points | Collision Points | — | 4 | Loop Over Each Point | `collision-foreach`<br>`collision-xynxy`<br>`tile-data-for-collision`<br>`tile-position-for-collision` | — |
| custom | custom.custom | Custom | — | 1 | Return Values<br>Custom Blocks | `return` | blocklist:custom-blocks |
| extensions | extensions.extensions | Extensions | — | 0 | — | — | blocklist:extension-blocks |

**Palette 其他统计**：spacer 21 个；label 6 个；button 8 个；blocklist 6 个；空分区 2 个。

**重复出现的 tag**：`eq` ×2；`screen-wh` ×2；`get-font-width2-new` ×2；`get-font-height2-new` ×2；`rgb-to-color` ×2。

Palette 中所有静态 tag 都能在 `blocks.xml` 找到对应积木定义。

**Palette 中未静态出现的 blocks.xml 积木**（271 个，含事件块、隐藏块及动态 blocklist 内容）：`init`、`draw`、`step`、`event-key-press-release`、`key-code`、`key-char`、`event-key-any-press-release`、`event-mouse-press-release`、`event-mouse-enter-exit-actor`、`event-mouse-enter-exit-region`、`gamepad-input`、`event-gamepad-any-press-release`、`event-device-swipe`、`mobile-multitouch`、`event-device-multitouch`、`event-focus-changed`、`event-delay`、`event-periodic`、`event-paused`、`event-actor-create-kill`、`actor-created-killed`、`event-type-create-kill`、`event-group-create-kill`、`event-actor-region`、`actor-entered-exited`、`event-type-region`、`event-group-region`、`event-actor-screen`、`event-type-screen`、`event-group-screen`、`other-actor`、`second-actor`、`this-actor`、`first-actor`、`collide-member-of-group`、`collide-actor-of-type`、`collide`、`event-collide-actortoactor`、`event-collide-actortotype`、`event-collide-actortogroup`、`event-collide-typetotype`、`event-collide-grouptogroup`、`event-sound-finished`、`event-channel-finished`、`event-screen-fullscreen`、`event-screen-screensize`、`event-screen-gamescale`、`event-att-number`、`event-att-equals`、`event-att-bool`、`event-custom`、`event-custom-block`、`event-custom-block-global`、`event-custom-code`、`event-custom-import`、`event-device-touch`、`event-device-touch-actor`、`event-collide-actor`、`event-collide-type`、`event-collide-group`、`custom-receive-message`、`custom-receive-message2`、`receive-message`、`receive-message-copy`、`loopindex`、`eq2`、`fps`、`show-fps`、`toggle-flxcont`、`toggle-flxpause`、`is-iphone-ipad`、`is-device`、`setgroup`、`foreach-shape-fixture`、`recycle`、`ignoregrav`、`getx`、`gety`、`getxc`、`getyc`、`getsx`、`getsy`、`getdx`、`getdy`、`getwidth`、`getheight`、`gethwidth`、`gethheight`、`setlayer`、`actorswithinlayer`、`setx`、`sety`、`setdx`、`setdy`、`changeav`、`backone`、`forwardone`、`toback`、`tofront`、`setcamanchor`、`actor-is-paused`、`set-friction`、`set-bounciness`、`moveTo`、`moveBy`、`spinTo`、`spinBy`、`fadeIn`、`fadeOut`、`filter-tint2`、`string-to-anim`、`ignore-screen-tolerance`、`bullet-mode`、`shape-sensorsolid`、`shape-destroy`、`shape-scale`、`actor-on-screen`、`actor-in-region`、`actor-of-type`、`actor-in-group`、`create-recycled-actor`、`joint`、`gravx`、`gravy`、`scenew`、`sceneh`、`scenewt`、`sceneht`、`tilew`、`tileh`、`set-tile-at`、`tile-exists-at`、`tileID-at`、`tileCollisionAt`、`tileColID-at`、`tilesetID-at`、`remove-tile-at`、`tile-data-at`、`showhide-layer`、`show-layer`、`hide-layer`、`fadeTo-layer`、`screenw`、`screenh`、`screenx`、`screeny`、`set-blend-layer`、`scene-reload`、`scene-change3`、`scene-reload-new`、`scene-change-new`、`pause-all`、`pause-all-group`、`increment`、`decrement`、`min`、`max`、`ln`、`exp`、`to-degrees`、`to-radians`、`str-same`、`str-before`、`str-after`、`str-toupper`、`str-tolower`、`for-each-item`、`get-val-actor`、`set-val-actor`、`get-val-actortype`、`set-val-actortype`、`get-val-bool`、`set-val-bool`、`get-val-camera`、`set-val-camera`、`get-val-color`、`set-val-color`、`get-val-float`、`set-val-float`、`get-val-joint`、`set-val-joint`、`get-val-region`、`set-val-region`、`get-val-scene`、`set-val-scene`、`get-val-sound`、`set-val-sound`、`get-val-text`、`set-val-text`、`hasvalue`、`hasnovalue`、`set-game-att-num`、`set-game-att-text`、`set-game-att-bool`、`set-game-att-list`、`get-game-att-num`、`get-game-att-text`、`get-game-att-bool`、`get-game-att-list`、`get-item-number`、`get-item-text`、`enable-gamepad`、`began-dragged-released-touch`、`touch-drag-release`、`touch-drag-release-actor`、`mousednew`、`mousep`、`mouser`、`keydown2new`、`keypress2`、`keyrelease2`、`amoused`、`amouseo`、`amouseh`、`amousep`、`amouser`、`swipe-show-hide`、`num-touches`、`enable-snippet`、`disable-snippet2`、`scene-enable-snippet`、`scene-disable-snippet`、`scene-snip-order`、`visit-site-response`、`save-success`、`load-success`、`toggle-fullscreen`、`saveload-success`、`curr-player-name`、`draw-rect`、`fill-rect`、`draw-roundrect`、`fill-roundrect`、`draw-circle`、`fill-circle`、`begin-drawfill-poly`、`begin-draw-poly`、`begin-fill-poly`、`end-poly`、`set-color2`、`set-stroke-color2`、`get-color`、`get-font`、`get-alpha`、`get-blend`、`set-blend`、`translate`、`translate-to`、`image-url-image`、`image-inst-layer`、`play-sound3`、`loop-sound3`、`fade-out`、`fade-in`、`collision-type`、`collision-actor`、`collision-terrain`、`collision-tile`、`collision-sensor`、`collision-shape-group-me`、`collision-shape-group`、`collision-actor1`、`collision-actor2`、`collision-isthisAB`、`collision-isthis1`、`collision-isthis2`、`collision-actorAB`、`collision-x`、`collision-y`、`collision-nx`、`collision-ny`。

## 4. 事件清单

来源：`events.xml`。事件块类型为 `type=event`（见 `blocks.xml`）；表中每个事件 Tag 都能在 `blocks.xml` 找到对应积木定义。中文列 `—` 表示 `zh_CN` 语言文件没有该键（本题包没有 `zh_CN/behavior-events.lang`）。

| 类别（id / EN） | 分区（id / EN） | 事件 Tag | 菜单 EN | 菜单 ZH | 描述 EN | 描述 ZH | 图标（icon / menuIcon） | 参数槽 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| basics / Basics | basics.basics / Basics | init | When Creating | — | Created | — | create / events/when-creating | #0 代码块(code-block) |
| basics / Basics | basics.basics / Basics | draw | When Drawing | — | Drawing | — | draw / events/when-drawing | #0 代码块(code-block) |
| basics / Basics | basics.basics / Basics | step | When Updating | — | Updating | — | step / events/when-updating | #0 代码块(code-block) |
| input / Input | input.universal / Universal | event-key-press-release | Keyboard | — | Keyboard | — | keyboard / events/keyboard | #0 控件(control)；#1 下拉(dropdown)[pressedReleased]；#2 代码块(code-block) |
| input / Input | input.universal / Universal | event-key-any-press-release | Any Key | — | Any Key | — | keyboard / events/keyboard | #0 下拉(dropdown)[anyPressedReleased]；#1 代码块(code-block)；#2 附着积木(attached-block)[key-code]；#3 附着积木(attached-block)[key-char] |
| input / Input | input.universal / Universal | event-focus-changed | Focus | — | Focus | — | target / events/target | #0 下拉(dropdown)[focusState]；#1 代码块(code-block) |
| input / Input | input.mouse-touch / Universal (Works for Mouse & Touch) | event-mouse-press-release | Click | — | Click | — | mouse-select / events/mouse | #0 下拉(dropdown)[pressedReleasedMovedDragged]；#1 代码块(code-block) |
| input / Input | input.mouse-touch / Universal (Works for Mouse & Touch) | event-mouse-enter-exit-actor | On Actor | — | On Actor | — | mouse-wheel / events/mouse-actor | #0 Actor 目标槽；#1 下拉(dropdown)[mouseStates]；#2 代码块(code-block) |
| input / Input | input.mouse-touch / Universal (Works for Mouse & Touch) | event-mouse-enter-exit-region | On Region | — | On Region | — | mouse-wheel / events/mouse-region | #0 区域(region)；#1 下拉(dropdown)[mouseStates]；#2 代码块(code-block) |
| input / Input | input.mobile / Mobile-Only | event-device-swipe | Swipe | — | Swipe | — | swipe / events/swipe | #0 下拉(dropdown)[upDownLeftRight]；#1 代码块(code-block) |
| input / Input | input.mobile / Mobile-Only | event-device-multitouch | Multi-Touch | — | Multi-Touch | — | touch / events/touch | #0 下拉(dropdown)[multitouch]；#1 代码块(code-block)；#2 附着积木(attached-block)[mobile-multitouch] |
| input / Input | input.desktop / Desktop-Only | event-gamepad-any-press-release | Any Button | — | Any Button | — | controller / events/controller | #0 下拉(dropdown)[anyPressedReleased]；#1 代码块(code-block)；#2 附着积木(attached-block)[gamepad-input] |
| time / Time | time.time / Time | event-delay | After N seconds | — | After N secs | — | clock-future / events/periodic | #0 数值(number)；#1 代码块(code-block) |
| time / Time | time.time / Time | event-periodic | Every N seconds | — | Every N secs | — | clock / events/do-later | #0 数值(number)；#1 代码块(code-block) |
| time / Time | time.game / Game | event-paused | Paused | — | Paused | — | clock / events/pause | #0 下拉(dropdown)[pauseState]；#1 代码块(code-block) |
| actors / Actors | actors.create-die / Created or Dies | event-actor-create-kill | Specific Actor | — | Actor Created | — | actor / events/actor | #0 下拉(dropdown)[actorCreateKill]；#1 Actor 目标槽；#2 代码块(code-block) |
| actors / Actors | actors.create-die / Created or Dies | event-type-create-kill | Actor of Type | — | Actor Created | — | actor / events/type | #0 下拉(dropdown)[actorCreateKill]；#1 Actor 类型(actortype)；#2 代码块(code-block)；#3 附着积木(attached-block)[actor-created-killed] |
| actors / Actors | actors.create-die / Created or Dies | event-group-create-kill | Member of Group | — | Actor Created | — | actor / events/group | #0 下拉(dropdown)[actorCreateKill]；#1 Actor 组(actorgroup)；#2 代码块(code-block)；#3 附着积木(attached-block)[actor-created-killed] |
| actors / Actors | actors.enter-exit-scene-screen / Enters or Leaves the Scene or Screen | event-actor-screen | Specific Actor | — | Enters Screen | — | actor / events/actor | #0 Actor 目标槽；#1 下拉(dropdown)[entersExits]；#2 下拉(dropdown)[sceneScreen]；#3 代码块(code-block) |
| actors / Actors | actors.enter-exit-scene-screen / Enters or Leaves the Scene or Screen | event-type-screen | Actor of Type | — | Enters Screen | — | actor / events/type | #0 Actor 类型(actortype)；#1 下拉(dropdown)[entersExits]；#2 下拉(dropdown)[sceneScreen]；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] |
| actors / Actors | actors.enter-exit-scene-screen / Enters or Leaves the Scene or Screen | event-group-screen | Member of Group | — | Enters Screen | — | actor / events/group | #0 Actor 组(actorgroup)；#1 下拉(dropdown)[entersExits]；#2 下拉(dropdown)[sceneScreen]；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] |
| actors / Actors | actors.enter-exit-region / Enters or Leaves a Region | event-actor-region | Specific Actor | — | Enters Region | — | actor / events/actor | #0 下拉(dropdown)[entersExits2]；#1 区域(region)；#2 Actor 目标槽；#3 代码块(code-block) |
| actors / Actors | actors.enter-exit-region / Enters or Leaves a Region | event-type-region | Actor of Type | — | Enters Region | — | actor / events/type | #0 下拉(dropdown)[entersExits2]；#1 区域(region)；#2 Actor 类型(actortype)；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] |
| actors / Actors | actors.enter-exit-region / Enters or Leaves a Region | event-group-region | Member of Group | — | Enters Region | — | actor / events/group | #0 下拉(dropdown)[entersExits2]；#1 区域(region)；#2 Actor 组(actorgroup)；#3 代码块(code-block)；#4 附着积木(attached-block)[actor-entered-exited] |
| collisions / Collisions | collisions.with / This Actor collides with ... | collide | Something Else | — | Actor - Any | — | collide / events/collision | #0 代码块(code-block)；#1 附着积木(attached-block)[this-actor]；#2 附着积木(attached-block)[other-actor] |
| collisions / Collisions | collisions.anywith / Any Actor collides with ... | event-collide-actortoactor | Specific Actor | — | Actor - Actor | — | collide / events/actor | #0 Actor 目标槽；#1 Actor 目标槽；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[second-actor] |
| collisions / Collisions | collisions.anywith / Any Actor collides with ... | event-collide-actortotype | Actor of Type | — | Actor - Type | — | collide / events/type | #0 Actor 目标槽；#1 Actor 类型(actortype)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[collide-actor-of-type] |
| collisions / Collisions | collisions.anywith / Any Actor collides with ... | event-collide-actortogroup | Member of Group | — | Actor - Group | — | collide / events/group | #0 Actor 目标槽；#1 Actor 组(actorgroup)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[collide-member-of-group] |
| collisions / Collisions | collisions.between / Collisions Between ... | event-collide-typetotype | Type & Type | — | Type - Type | — | collide / events/type | #0 Actor 类型(actortype)；#1 Actor 类型(actortype)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[second-actor] |
| collisions / Collisions | collisions.between / Collisions Between ... | event-collide-grouptogroup | Group & Group | — | Group - Group | — | collide / events/group | #0 Actor 组(actorgroup)；#1 Actor 组(actorgroup)；#2 代码块(code-block)；#3 附着积木(attached-block)[first-actor]；#4 附着积木(attached-block)[second-actor] |
| sound / Sound | sound.sound / Sound | event-sound-finished | Sound is done | — | Sound is done | — | sound / events/sound | #0 声音(sound)；#1 代码块(code-block) |
| sound / Sound | sound.sound / Sound | event-channel-finished | Channel is done | — | Channel is done | — | sound / events/sound-channel | #0 数值(number)；#1 代码块(code-block) |
| mobile / Mobile | mobile.monetization / Monetization | （空分区） | — | — | — | — | — | — |
| mobile / Mobile | mobile.services / Game Services | （空分区） | — | — | — | — | — | — |
| screen / Screen | screen.screen / Screen | event-screen-fullscreen | Fullscreen | — | Fullscreen | — | screen-fullscreen / events/screen-fullscreen | #0 代码块(code-block) |
| screen / Screen | screen.screen / Screen | event-screen-screensize | Screen Size | — | Screen Size | — | screen-screensize / events/screen-screensize | #0 代码块(code-block) |
| attributes / Attributes | attributes.attributes / Attributes | event-att-number | Number | — | Number | — | vars / events/att-number | #0 下拉(dropdown)[supplier:var:number]；#1 下拉(dropdown)[greaterLessThan]；#2 数值(number)；#3 代码块(code-block) |
| attributes / Attributes | attributes.attributes / Attributes | event-att-equals | Equality | — | Equality | — | vars / events/att-any | #0 下拉(dropdown)[supplier:var:any]；#1 下拉(dropdown)[equalUnequal]；#2 下拉(dropdown)[supplier:var:any]；#3 代码块(code-block) |
| attributes / Attributes | attributes.attributes / Attributes | event-att-bool | Boolean | — | Boolean | — | vars / events/att-bool | #0 下拉(dropdown)[supplier:var:boolean]；#1 布尔(boolean)；#2 代码块(code-block) |
| extensions / Extensions | extensions.extensions / Extensions | （空分区） | — | — | — | — | — | — |
| advanced / Advanced | advanced.custom-events / Custom Events | event-custom | Custom Event | — | Custom Event | — | arrow-0 / events/do-later | #0 代码(code)；#1 代码块(code-block) |
| advanced / Advanced | advanced.custom-blocks / Custom Blocks | event-custom-block | Custom Block | — | Custom Block | — | console / events/basic | #0 代码块(code-block) |
| advanced / Advanced | advanced.custom-blocks / Custom Blocks | event-custom-block-global | Global Custom Block | — | Global Block | — | console / events/basic | #0 代码块(code-block) |
| advanced / Advanced | advanced.custom-code / Code | event-custom-code | Custom Code | — | Code | — | console / events/advanced | #0 代码块(code-block) |
| advanced / Advanced | advanced.custom-code / Code | event-custom-import | Custom Import | — | Import | — | console / events/advanced | #0 代码块(code-block) |

**events.xml 统计**：11 个分类、22 个分区（3 个空分区），42 个事件定义，6 个 `<seperator />`。

**未列入 events.xml 的 `type=event` 积木**（10 个，仍可在积木清单的 events 分类中查到）：`event-screen-gamescale`、`event-device-touch`、`event-device-touch-actor`、`event-collide-actor`、`event-collide-type`、`event-collide-group`、`custom-receive-message`、`custom-receive-message2`、`receive-message`、`receive-message-copy`。

## 5. 本地化与数据质量

中文来源只有 `zh_CN/behavior-blocks.lang`；`zh_CN/behavior-blockhelp.lang` 只有注释（0 个键），也没有 `zh_CN/behavior-events.lang`。英文缺失时 Markdown 用 `⚠@key` 保留原键，绝不把缺失文本编造成译文。

| 范围 | 总数 | 英文命中 | 中文命中 | 英文缺失 | 中文缺失 | 来源/备注 |
| --- | --- | --- | --- | --- | --- | --- |
| 积木名（blocks.xml spec） | 697 | 697/697 | 141/697 | — | 556 | en/behavior-blocks.lang；zh_CN/behavior-blocks.lang |
| 积木帮助（blocks.xml help） | 697 | 691/697 | 0/697 | 6 | 697 | en/behavior-blockhelp.lang；zh_CN/behavior-blockhelp.lang（仅注释） |
| 下拉选项（顶层 dropdown <c>） | 334 | 328/334 | 17/334 | 6 | 317 | 动态 supplier 下拉的选项在运行时产生，不计入 |
| Palette 引用的键 | 212 | 205/212 | 19/212 | 7 | 193 | category/section/header/label/button 的 title/text |
| events.xml 引用的键 | 78 | 78/78 | 0/78 | — | 78 | category/section title、menuText、description；无 zh_CN/behavior-events.lang |
| 全部被引用键（去重） | 1860 | 1841/1860 | 149/1860 | 19 | 1711 | 四项来源合并去重 |

### 5.1 已知缺口与源数据异常

- **英文积木帮助缺失（6）**：`mobile-multitouch`（`@event.helper.mobile.multitouch.help`）；`event-device-touch-actor`（`@event.device.touch.actor.help`）；`shape-sensorsolid`（`@sactor.shape.sensorsolid.help`）；`shape-destroy`（`@sactor.shape.destroy.help`）；`shape-scale`（`@sactor.shape.scale.help`）；`collision-terrain`（`@collision.terrain.help`）。
- **Palette 英文键缺失（7）**：`@att.getset`、`@att.new`、`@att.ops`、`@att.show`、`@sb.var.add`、`@sb.var.addlist`、`@sb.var.addmap`。
- **下拉选项英文缺失（6）**：`scaleMode` / `@mobile.settings.basic.scale.none`（code=`ScaleMode.NO_SCALING`）；`scaleMode` / `@mobile.settings.basic.scale.full`（code=`ScaleMode.FULLSCREEN`）；`scaleMode` / `@mobile.settings.basic.scale.stretch`（code=`ScaleMode.STRETCH_TO_FIT`）；`scaleMode` / `@mobile.settings.basic.scale.scale1`（code=`ScaleMode.SCALE_TO_FIT_LETTERBOX`）；`scaleMode` / `@mobile.settings.basic.scale.scale2`（code=`ScaleMode.SCALE_TO_FIT_FILL`）；`scaleMode` / `@mobile.settings.basic.scale.scale3`（code=`ScaleMode.SCALE_TO_FIT_FULLSCREEN`）。
- **中文事件键缺失**：`events.xml` 共引用 78 个唯一键，中文命中 0 个，缺失 78 个；category/section 标题、menuText 与 description 均无中文（`event-delay` / `event-periodic` 在积木清单中的中文来自 `blocks.xml spec` 的 `@flow.dolater` / `@flow.periodic`，不是事件菜单/描述的中文）。
- **中文积木帮助**：0/697（`zh_CN/behavior-blockhelp.lang` 为空注释文件）。
- **重复且冲突的帮助键**：`collision.actor.help` 被 `collision-actor` 使用，`en/behavior-blockhelp.lang` 中出现两种值：“Returns true if the other actor was an actor.”；“Returns true if the other actor was terrain.”。本知识库取首次出现的值，JSON `helpVariants` 保留两种值。
- **语言文件重复键**：`en/behavior-blockhelp.lang` / `collision.actor.help`（值冲突）；`en/behavior-blocks.lang` / `up`（重复 2 次，值相同）；`en/behavior-blocks.lang` / `down`（重复 3 次，值相同）；`en/behavior-blocks.lang` / `release`（重复 2 次，值相同）；`en/behavior-blocks.lang` / `released`（重复 2 次，值相同）。
- **`zh_CN` 可疑译文/原样保留**：
  - `num.more`：EN `%0 > %1`；ZH `%0 < %1`。源文件中 zh_CN 写作 '%0 < %1'，与英文 '%0 > %1' 的“大于”方向相反，疑似译文/符号错误。
  - `num.rand`：EN `random float between 0.0 and 1.0`；ZH `随机挑选一个数float???`。源文件中文值含 '随机挑选一个数float???'，疑为未清理的占位/调试文本。
  - `sactor.setanim`：EN `switch animation to %1 for %0`；ZH `转换漫画至 %0`。源文件中文值为 '转换漫画至 %0'，疑为机器直译（应为“切换动画”一类）；保留源文。
- **未被引用的英文帮助键**：49 个（保留在 JSON `localization.unusedHelpKeys` 中）。
- **动态下拉**：43 个字段没有顶层 `id`，而是 `<choices supplier="..."/>`；选项由 supplier（如 `var:number`、`var:actor`）在运行时决定，因此不展开具体选项，只在参数槽与下拉选项列标记 `supplier:...（动态）`。

### 5.2 覆盖统计（供快速核对）

- 英文：积木名 697/697；积木帮助 691/697；下拉选项 328/334；Palette 键 205/212；事件键 78/78。
- 中文：积木名 141/697；积木帮助 0/697；下拉选项 17/334；Palette 键 19/212；事件键 0/78。

## 6. JSON 结构与检索说明

- 同目录 [`stencyl-knowledge-base.json`](stencyl-knowledge-base.json) 使用 UTF-8、`ensure_ascii=False`、两空格缩进；顶层 `schema=stencyl-block-knowledge-base`。
- `blocks` 是 **以积木 tag 为键的对象**（如 `blocks["actor-set-prop"]`），包含 `name/help/slots/paletteRefs`；`dropdowns` 是以顶层 dropdown id 为键的对象，选项列表保留了 `text/code/en/zh`。
- `palette.categories[].sections[].items` 保留 palette 顺序与控件结构；`palette.tagIndex[tag]` 是一键反查“这个积木出现在哪些分类/分区/header”；`palette.blocksNotInPalette` 列出未静态出现的积木。
- `events` 以事件 Tag 为键（含 `menuText/description/icon/menuIcon/categoryId/sectionId/blockDefinition`）；`eventOrder` 保持 `events.xml` 顺序，`eventCategories` 保留事件分类/分区结构。
- `localization.index` 汇总全部 1860 个被引用的唯一键及其 `en/zh/enRaw/zhRaw/enSource/zhSource/enStatus/zhStatus`；`localization.coverage`、`missing*`、`duplicates`、`helpVariants`、`zhCaveats` 用于审计。
- `actorTargetRule` 把 Actor 目标槽规则结构化为 `rules` 数组；`stats` 汇总各维度计数，`source.files` 提供源文件名、字节数、SHA-256。
