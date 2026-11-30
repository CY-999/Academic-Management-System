# Academic Management System

这是一个本科软件工程团队实践项目，使用 C/C++ 和 EasyX 实现 Windows 教务管理桌面应用。系统将学生、课程、素质评价、文件读写和界面交互拆分为独立模块，通过本地文本文件保存数据。

## Features

- 管理员、教师和学生从同一入口登录，进入各自的操作界面。
- 管理学生、教师、课程和成绩，支持新增、修改、删除、查询、排序和筛选。
- 根据成绩计算 GPA，提供成绩排序、课程均分、及格率和优秀率等统计。
- 记录科研成果与竞赛获奖，支持查询和维护素质评价记录。
- 使用 EasyX 和自定义按钮、输入框及表格组件构建 GUI，支持学生、教师和课程 CSV 导入导出及操作日志。

## Repository Structure

| 路径 | 内容 |
| --- | --- |
| `Code/` | Visual Studio 解决方案、项目文件及业务和 GUI 源码 |
| `data/` | 四个启动必需的文本数据文件，初始内容均为虚构演示数据 |
| `import/` | 学生、教师和课程 CSV 导入示例 |
| `Report illustration/` | 程序加载的背景图和标志 |
| `assets/screenshots/` | 登录页和管理员首页截图 |
| `LICENSE` | MIT 许可证及原有版权声明 |

## Build & Usage

1. 在 Windows 上使用 Visual Studio 2022，安装「使用 C++ 的桌面开发」工作负载，确保包含 MSVC v143 和 Windows 10 SDK。为该 Visual Studio 实例配置 EasyX 头文件和库。项目使用 Unicode 字符集，原有中文源码和数据使用 GBK，建议在简体中文 Windows 系统区域设置下构建和运行。
2. 打开 `Code/AcademicManagementSystem.sln`，选择 `Debug | x64`。在项目属性的「配置属性 → 调试」中，将所选配置的「工作目录」设为 `$(SolutionDir)..`，使程序从仓库根目录读取数据与图片。
3. 在仓库根目录执行以下 PowerShell 命令以准备日志和导出目录，然后按 F5 编译运行。

   ```powershell
   New-Item -ItemType Directory -Force -Path log, export | Out-Null
   ```

4. 在登录窗口输入下表的凭据，即可进入对应角色的界面。CSV 导入读取 `import/Stu.csv`、`import/Tch.csv` 或 `import/Crs.csv`，导出写入 `export/`，日志写入 `log/Log.log`。

| 角色 | 演示账号 | 演示密码 |
| --- | --- | --- |
| 管理员 | `90000001` | `demo-admin` |
| 教师 | `90000002` | `demo-teach` |
| 学生 | `90000003` | `demo-study` |

这些账号对应虚构数据，密码以明文保存在演示文件中，仅供本地演示。

## Screenshots

<img src="assets/screenshots/login.png" alt="登录界面" width="760">

<img src="assets/screenshots/administrator.png" alt="管理员首页" width="760">
