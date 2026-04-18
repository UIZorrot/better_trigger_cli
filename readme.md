Originally from TheLazzoro's BetterTriggers:
https://github.com/TheLazzoro/BetterTriggers

# BetterTriggers CLI 使用说明

这个工具的本质用途是：从 Warcraft III 地图中提取并解析触发器相关数据，尤其是关联触发器文件，方便查看、分析与后续处理。

当前 CLI 对外操作主要体现为“导入地图 -> 解析成项目”和“项目 -> 构建回地图”两步。

## 核心能力

- 提取地图中的触发器相关文件（如 `wts` / `wtg` / `wct` 等）。
- 将解析结果组织为 BetterTriggers 项目结构，便于版本管理和二次处理。

## 命令总览

```text
import -m <MapPath> -o <OutputDirectory>
build -p <ProjectPath> [-o <OutputDirectory>]
```

- `import`：从 `.w3x/.w3m` 地图中提取并解析触发器数据（包含 `wts`），导出为 BetterTriggers 项目。
- `build`：将 BetterTriggers 项目重新构建为地图文件。

## 1. 导入地图（import）

```powershell
.\BetterTriggers.CLI.exe import -m "D:\Maps\MyMap.w3x" -o "D:\Work\MyMapProject"
```

参数说明：
- `-m`：输入地图路径（`.w3x` 或 `.w3m`）。
- `-o`：导出项目目录（不存在会自动创建）。该目录中可查看解析后的触发器相关内容。

## 2. 构建地图（build）

```powershell
.\BetterTriggers.CLI.exe build -p "D:\Work\MyMapProject"
```

可选指定输出目录：

```powershell
.\BetterTriggers.CLI.exe build -p "D:\Work\MyMapProject" -o "D:\Work\dist"
```

参数说明：
- `-p`：BetterTriggers 项目目录。
- `-o`：输出目录（可选）。不传时默认输出到项目下的 `dist` 文件夹。

## 注意事项

- 首次运行会初始化 Warcraft III 数据索引，耗时会比后续运行长一些。
- 路径中有空格时请使用引号。
- 建议在 PowerShell 中执行以上命令。
