# Android最佳实践

### [隐私与安全](http://developer.android.com/training/best-security.html)
* **安全小贴士**
* **HTTPS和SSL安全**
* **升级Security Provider免遭SSL攻击**
* **企业级开发**

1. 通过设备管理策略提升安全性
2. 管理Profiles，保证兼容性

### [性能最佳实践](http://developer.android.com/training/best-performance.html)
* **管理应用的内存**
* **性能小贴士**
* **提高布局的性能**

1. 优化布局层级
2. 通过<include/>重用布局
3. 按需加载Views
4. 让ListView滑动如飞

* **电池续航优化**

1. 监控充电状态和电池电量
2. 检测监控Docking类型和状态
3. 检测监控链接状态
4. 按需接收广播

* **多线程操作**

1. 在线程中运行指定代码
2. 创建多线程管理器
3. 在线程池中运行代码
4. 与UI线程通讯

* **保证应用的响应性**
* **JNI小贴士**
* **Android SMP简介**

### [后台任务](http://developer.android.com/training/best-background.html)
* **运行后台服务**

1. 创建后台服务
2. 发送工作请求到后台服务
3. 报告工作状态

* **后台加载数据**

1. 通过CursorLoader进行数据库查询
2. 处理结果

* **管理设备的唤醒状态**

1. 让设备一直醒
2. 重复闹钟的调度

### [用户输入](http://developer.android.com/training/best-user-input.html)
* **触屏手势的使用**

1. 检测常用手势
2. 运动检测
3. 滚动手势的动画
4. 多指手势处理
5. 拖拽与缩放
6. 管理ViewGroup的触屏事件

* **处理键盘输入**

1. 指定输入法类型
2. 处理输入法可见性
3. 键盘导航支持
4. 处理键盘事件

* **游戏杆支持**

1. 处理游戏杆事件
2. 游戏杆在各个Android版本中的支持
3. 同事支持多个游戏杆

### [用户接口](http://developer.android.com/training/best-ui.html)
* **为多屏设计**

1. 支持不同的屏幕尺寸
2. 支持不同的屏幕密度
3. 实现自适配的UI Flows

* **自定义Views**

1. 创建自定义的View类
2. 实现自定义绘制
3. 增加View交互
4. 优化View

* **UI向后兼容**

1. 新APIs的抽象
2. 提供新APIs代理
3. 为老APIs提供实现
4. 使用版本敏感的组件

* **Implementing Accessibility**

1. Developing Accessible Applications
2. Developing Accessibility Services

* **Managing the System UI**

1. Dimming the System Bars
2. Hiding the Status Bar
3. Hiding the Navigation Bar
4. Using Immersive Full-Screen Mode
5. Responding to UI Visibility Changes

* **Creating Apps with Material Design**

1. Getting Started
2. Using the Material Theme
3. Creating Lists and Cards
4. Defining Shadows and Clipping Views
5. Working with Drawables
6. Defining Custom Animations
7. Maintaining Compatibility

### [Best Practices for Interaction and Engagement](http://developer.android.com/training/best-ux.html)
* **Designing Effective Navigation**

1. Planning Screens and Their Relationships
2. Planning for Multiple Touchscreen Sizes
3. Providing Descendant and Lateral Navigation
4. Providing Ancestral and Temporal Navigation
5. Putting it All Together: Wireframing the Example App

* **Implementing Effective Navigation**

1. Creating Swipe Views with Tabs
2. Creating a Navigation Drawer
3. Providing Up Navigation
4. Providing Proper Back Navigation
5. Implementing Descendant Navigation

* **Notifying the User**

1. Building a Notification
2. Preserving Navigation when Starting an Activity
3. Updating Notifications
4. Using Big View Styles
5. Displaying Progress in a Notification

* **Adding Search Functionality**

1. Setting up the Search Interface
2. Storing and Searching for Data
3. Remaining Backward Compatible

* **Making Your App Content Searchable by Google**

1. Enabling Deep Links for App Content
2. Specifying App Content for Indexing

### [Best Practices for Testing](http://developer.android.com/training/testing.html)
1. Setting Up Your Test Environment
2. Creating and Running a Test Case
3. Testing UI Components
4. Creating Unit Tests
5. Creating Functional Tests

**[F] 凡是不能自动化的测试都是耍流氓**