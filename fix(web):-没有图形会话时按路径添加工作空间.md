fix(web): 没有图形会话时按路径添加工作空间

Linux 容器没有系统目录选择器，POST /api/v1/workspaces/choose 直接返回
workspace_picker_unsupported（501），界面只显示“Buildr Web 处理请求失败”。

- /workspaces/choose 接受可选 rootPath：绝对路径且目录存在时直接进入选择流程；
  相对路径、不存在或非目录返回 workspace_directory_invalid（409）与可读原因。
- Buildr Web 在选择器不可用时切换为绝对路径输入，提交后继续原有准备流程。
- 目录选择器错误文案改为提示输入本机目录的绝对路径。
- 新增 choose 单元测试，覆盖显式路径、非法路径与选择器回退三种情况。
