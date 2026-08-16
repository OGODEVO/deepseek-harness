# Agent Note: settling 期的 composer 在座位重新可见时取回焦点

Status: implemented

[English](2026-08-16-settling-composer-refocus.md) | 中文

## 问题

当某个会话正在回放、其 hero/停靠形态尚不可知时（`settling` 相位：`composerPhase === 'blank'`、`openState === 'loading'`、且摘要未能证明空白），ConversationRoot 用 CSS `visibility: hidden` 隐藏整个 composer 座位。这个隐藏本身是有意为之——它防止先闪现居中 hero 再跳到停靠栏（或相反）。

composer 输入框的解锁聚焦 effect（挂载 / 会话切换）对这个窗口一无所知。座位隐藏期间会话作用域已经存在，于是该 effect 恰好在这个窗口内运行——而对 `visibility: hidden` 子树内的元素调用 focus 是浏览器的空操作（已在 Chromium 实测：`activeElement` 不会移到隐藏的 textarea 上）。加载结束、座位重新可见时，没有任何东西重新运行该 effect：其依赖（`locked`、`sessionId`）从未变化。composer 以「无聚焦 textarea」的状态浮现，按键落在 `document.body` 上，直到用户点击输入卡片或切换会话。

在慢速主机或远程连接下，settling 窗口长达数秒，而且故障是间歇性的——快速加载与已缓存摘要会完全跳过该窗口——用户看到的就是「输入栏不停地关掉」「我在打字但什么都出不来」。窗口内还有第二个隐患：Chromium 会让已被聚焦的元素在祖先变为 `visibility: hidden` 时保留 `activeElement` 身份，同时丢弃其按键投递，于是打字中途遇到重连触发的 settle 会静默丢弃输入。

## 决策

`ConversationRoot` 现在把它对 `settling` 的计算结果作为 `hidden` owner prop 传给输入栏（父级已知事实的正规通道），输入栏的解锁聚焦 effect 对其做守卫并以其重新武装：隐藏期间不做聚焦尝试，座位恢复可见的那一刻聚焦交接再次运行。该 prop 属于 composer 输入栏契约（`ComposerBarOwnerProps.hidden`），任何替换实现都能得到同一事实。

窗口内的按键丢弃行为保持不变：无论怎样这些按键都会丢失（没有任何已渲染的元素接收它们），而真正有意义的修复——composer 一旦可聚焦就立即获得焦点——正是重新武装的 effect 所提供的。

## 曾考虑的替代方案

**进入 settling 时 blur、离开时 refocus。** 单独的 blur 不改变任何用户可见行为（有没有它按键都会被丢弃），而 refocus 那一半正是本次改动所实现的；加 blur 只会扩大 diff。

**不再隐藏座位、接受闪烁。** 隐藏解决的是真实、已测量的闪烁（启动自动选中场景）；移除它等于用「每次慢速打开都必然闪一次布局」去换「间歇性的焦点丢失」。

**在 ConversationRoot 里用 `requestAnimationFrame` 轮询聚焦。** 由 owner 伸手进 slot 子组件的 DOM 破坏了四份额纪律所划定的 slot 边界；owner prop 才是正规通道，而且更小。

## 后果

- 在 settling 窗口内挂载或解锁的 composer，现在会在座位恢复可见时获得焦点；启动自动选中、重连 resync 或任何慢速会话打开之后，无需点击即可输入。
- `ComposerBarOwnerProps` 增加 `hidden?: boolean`；既有的输入栏占位实现可以安全忽略它（可选，默认 false）。
- 隐藏窗口期间输入的按键仍会被丢弃；要缓存它们就得不隐藏座位，即上文否决的闪烁取舍。

## 测试

`packages/client/ui-conversation/tests/input-bar.client.spec.tsx` 新增一个用例：以 `hidden: true` 挂载的输入栏不取焦点，清除该 prop 的重渲染执行聚焦交接（`preventScroll: true`），与旁边的会话切换重聚焦用例一致。`pnpm run test:gui` 通过（272 个文件，3758 个测试）。
