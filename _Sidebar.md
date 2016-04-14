#### 使用引导

- [全屏主题情况](https://github.com/Jacksgong/JKeyboardPanelSwitch/wiki/%E5%85%A8%E5%B1%8F%E4%B8%BB%E9%A2%98%E6%83%85%E5%86%B5)
- [非全屏主题情况](https://github.com/Jacksgong/JKeyboardPanelSwitch/wiki/%E9%9D%9E%E5%85%A8%E5%B1%8F%E4%B8%BB%E9%A2%98%E6%83%85%E5%86%B5)

#### 基本原理

- [键盘高度计算][KeyboardUtil_calculateKeyboardHeight_link]
- [键盘是否显示计算][KeyboardUtil_calculateKeyboardShowing_link]
- 闪动处理
  - [根布局处理][KPSwitchRootLayoutHandler_link]
  - [全屏主题情况][KPSwitchFSPanelLayoutHandler_link]
  - [非全屏主题情况][KPSwitchPanelLayoutHandler_link]

[KeyboardUtil_calculateKeyboardHeight_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/util/KeyboardUtil.java#L197
[KeyboardUtil_calculateKeyboardShowing_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/util/KeyboardUtil.java#L248
[KPSwitchRootLayoutHandler_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/handler/KPSwitchRootLayoutHandler.java
[KPSwitchPanelLayoutHandler_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/handler/KPSwitchPanelLayoutHandler.java
[KPSwitchFSPanelLayoutHandler_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/handler/KPSwitchFSPanelLayoutHandler.java