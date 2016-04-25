#### 使用引导

- [全屏主题 或者 透明状态栏主题并且在`fitsSystemWindows=false` 情况下使用引导](https://github.com/Jacksgong/JKeyboardPanelSwitch/wiki/%E5%85%A8%E5%B1%8F%E4%B8%BB%E9%A2%98-%E6%88%96%E8%80%85-%E9%80%8F%E6%98%8E%E7%8A%B6%E6%80%81%E6%A0%8F%E4%B8%BB%E9%A2%98%E5%B9%B6%E4%B8%94%E5%9C%A8fitsSystemWindows=false-%E6%83%85%E5%86%B5%E4%B8%8B%E4%BD%BF%E7%94%A8%E5%BC%95%E5%AF%BC)
- [非全屏主题 或者 透明状态栏主题并且在`fitsSystemWindows=true` 情况下使用引导](https://github.com/Jacksgong/JKeyboardPanelSwitch/wiki/%E9%9D%9E%E5%85%A8%E5%B1%8F%E4%B8%BB%E9%A2%98-%E6%88%96%E8%80%85-%E9%80%8F%E6%98%8E%E7%8A%B6%E6%80%81%E6%A0%8F%E4%B8%BB%E9%A2%98%E5%B9%B6%E4%B8%94%E5%9C%A8fitsSystemWindows=true-%E6%83%85%E5%86%B5%E4%B8%8B%E4%BD%BF%E7%94%A8%E5%BC%95%E5%AF%BC)

#### 基本原理

- [键盘高度计算][KeyboardUtil_calculateKeyboardHeight_link]
- [键盘是否显示计算][KeyboardUtil_calculateKeyboardShowing_link]
- 闪动处理
  - [根布局处理][KPSwitchRootLayoutHandler_link]
  - [全屏主题情况][KPSwitchFSPanelLayoutHandler_link]
  - [非全屏主题情况][KPSwitchPanelLayoutHandler_link]

#### 参与开发

- [提交PR说明](https://github.com/Jacksgong/JKeyboardPanelSwitch/wiki/%E6%AC%A2%E8%BF%8E%E6%8F%90%E4%BA%A4-Pull-requests)

[KeyboardUtil_calculateKeyboardHeight_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/util/KeyboardUtil.java#L214
[KeyboardUtil_calculateKeyboardShowing_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/util/KeyboardUtil.java#L266
[KPSwitchRootLayoutHandler_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/handler/KPSwitchRootLayoutHandler.java
[KPSwitchPanelLayoutHandler_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/handler/KPSwitchPanelLayoutHandler.java
[KPSwitchFSPanelLayoutHandler_link]: https://github.com/Jacksgong/JKeyboardPanelSwitch/blob/master/library/src/main/java/cn/dreamtobe/kpswitch/handler/KPSwitchFSPanelLayoutHandler.java