# project-10
修复 `NotificationBell.tsx` 中通知下拉列表的bug：当前点击通知铃铛图标会弹出通知列表，但列表内通知项点击“标记已读”后，只更新了本地状态，没有调用 `markAsRead` 
