# ccrl11859701 - claude (claude-opus-4-6-20260205)

修复 `NotificationBell.tsx` 中通知下拉列表的bug：当前点击通知铃铛图标会弹出通知列表，但列表内通知项点击“标记已读”后，只更新了本地状态，没有调用 `markAsRead` API，导致刷新后已读通知又变回未读状态。需要确保点击后同时调用API并处理 loading 状态（按钮禁用、显示加载中），以及 API 失败时的错误提示（比如 toast 通知）。另外，列表为空时也要显示“暂无新通知”的空状态提示。

## Requirements
- Language: TypeScript
- Type: 外部前端bug修复
- Model: claude
- Please implement a complete solution in the src/ directory
- Make sure the code is runnable