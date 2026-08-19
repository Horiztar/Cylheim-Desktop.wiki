# Cylheim v4.4.0 使用手册

Cylheim 是 Cytus II 谱面编辑器与创作工具。本手册以 v4.4.0 的简体中文公开界面为准，适用于 Windows、macOS 与 Linux 跨平台版，不适用于已停止维护的 WPF 版。

## 第一次使用

1. [[安装与更新|Installation]]
2. [[创建项目、谱面并完成第一次保存|Getting-Started]]
3. [[认识工作区、菜单、工具栏与时间轴|Workspace-Reference]]
4. [[学习鼠标与组合手势|Editor-Mouse-and-Gestures]]
5. [[预览并检查谱面|Playback-and-Export]]

## 按工作区域查找

| 区域 | 手册 |
| --- | --- |
| 欢迎页、标签页、菜单、工具栏、状态栏 | [[工作区与菜单|Workspace-Reference]] |
| 放置、选择、拖动、右键、自由变换 | [[鼠标与手势|Editor-Mouse-and-Gestures]] |
| 镜像、转换、连接、微调与选择命令 | [[编辑命令|Editor-Commands]] |
| 项目谱面和音频、背景、图标等资源 | [[资源管理与谱面配置|Resources-and-Chart-Configuration]] |
| Time Base、页面、速度、事件和音符字段 | [[谱面与属性面板|Chart-and-Properties]]、[[页面|Pages]]、[[速度|Tempos]]、[[事件|Events]]、[[音符|Notes]] |
| 曲线、剪贴板和自动检查 | [[曲线工具|Curve-Tool]]、[[剪贴板历史|Clipboard-History]]、[[谱面检查|Chart-Inspection]] |
| 演示、视频和 Cytoid 关卡 | [[预览、演示与视频导出|Playback-and-Export]]、[[Cytoid 导入与导出|Cytoid-Import-and-Export]] |
| 备份、迁移和异常处理 | [[保存、备份与迁移|Data-Backup-and-Migration]]、[[故障排查|Troubleshooting]] |

## 阅读约定

- `Ctrl/Cmd` 表示 Windows/Linux 使用 `Ctrl`，macOS 使用 `Cmd`；`Alt` 在 macOS 上对应 `Option`。
- Tick 是谱面的节拍坐标；X 通常以 `0`（最左）到 `1`（最右）表示。
- 表格中的“选择”只改变当前操作对象；真正修改模型后仍须保存谱面。
- 标为“危险”的操作可能覆盖、裁掉或丢弃数据。执行前先保存，并确认 [[备份机制|Data-Backup-and-Migration#备份的位置与恢复]] 可用。

界面文案和行为会随版本调整。使用其他版本时，请同时查看 [GitHub Releases](https://github.com/Horiztar/Cylheim-Desktop/releases)。
