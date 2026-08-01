# Chapter03 —— Android UI 基础与事件处理教学示例

本项目是一个 Android 教学示例工程(教材第 3 章),系统演示了 Android 常用 **UI 布局**、**基础控件** 以及 **事件处理** 的用法。每个功能点对应一个独立的 `Activity`,便于在学习时逐项运行与对照源码。

## ✨ 功能特性

### 📐 布局(Layout)
- `LayoutActivity` — 线性布局 `LinearLayout`、相对布局 `RelativeLayout`、表格布局 `TableLayout`、绝对布局 `AbsoluteLayout` 的对比演示

### 🧩 基础控件(Widget)
- `TextViewDemoActivity` — 文本框 `TextView`
- `EditTextDemoActivity` — 输入框 `EditText`
- `ImageViewDemoActivity` — 图片视图 `ImageView`
- `CheckBoxDemoActivity` — 复选框 `CheckBox`
- `RadioButtonActivity` — 单选按钮 `RadioButton`
- `ToggleButtonDemoActivity` — 开关按钮 `ToggleButton`
- `SwitchDemoActivity` — 开关 `Switch`
- `ProgressDemoActivity` — 进度条 `ProgressBar`(启动入口)
- `DialogDemoActivity` — 对话框 `Dialog`

### 🖱 事件处理(Event)
- `AnonymousBtnActivity` — 匿名内部类方式绑定按钮点击事件
- `InnerClassBtnActivity` — 内部类方式绑定按钮点击事件
- `BindTagActivity` — 通过 `android:onClick` 标签绑定事件
- `EventBtnActivity` — 事件处理综合示例
- `KeyDownActivity` — 按键事件 `KeyEvent`
- `KeyTouchActivity` — 触摸事件 `TouchEvent`
- `FocusEventActivity` — 焦点事件处理

### 🔐 综合实战
- `LoginActivity` — 登录界面综合示例

## 🛠 技术栈

| 项 | 版本 / 说明 |
| --- | --- |
| 语言 | Java 1.8 |
| 构建工具 | Gradle (AGP 7.1.2) |
| compileSdk | 32 |
| minSdk | 19 |
| targetSdk | 32 |
| applicationId | `com.example.zhaokl.chapter03` |
| 依赖库 | AndroidX AppCompat 1.3.0 / Material 1.4.0 / ConstraintLayout 2.0.4 |

## 📁 项目结构

```
Chapter03/
├── app/
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/example/zhaokl/chapter03/
│       │   │   ├── MainActivity.java
│       │   │   ├── *Activity.java            # 各功能演示 Activity
│       │   │   └── ...
│       │   └── res/
│       │       ├── layout/                   # 各演示界面布局
│       │       ├── drawable/                 # 图片与 selector 资源
│       │       ├── values/                   # strings / colors / themes
│       │       └── mipmap-*/                 # 应用图标
│       ├── test/                             # 单元测试
│       └── androidTest/                      # 仪器化测试
├── build.gradle
├── settings.gradle
├── gradle.properties
└── gradlew / gradlew.bat
```

## 🚀 运行方式

### 环境要求
- Android Studio
- JDK 8 及以上
- Android SDK(API 32)

### 步骤
1. 使用 Android Studio 打开本项目根目录。
2. 等待 Gradle 同步完成(首次同步会下载依赖,请保持网络畅通)。
3. 连接真机或启动模拟器。
4. 点击 **Run ▶** 运行 `app` 模块。

> 默认启动入口为 `ProgressDemoActivity`(见 `AndroidManifest.xml`)。可在 Manifest 中调整 `MAIN` / `LAUNCHER` intent-filter 切换启动的演示界面。

## 📝 说明

本项目为教学配套源码,代码结构清晰、注释友好,适合 Android 初学者学习 UI 与事件处理基础。如发现问题或希望补充示例,欢迎提 Issue 或 PR。
