<p align="center">
  <img src="docs/logo.png" width="120" alt="Curlyoung 标志">
</p>

<h1 align="center">Curlyoung Codex Template</h1>

<p align="center">面向智能体辅助科研与工程实践的 Python 项目模板</p>

<p align="center">
  <a href="pyproject.toml"><img alt="Python 3.12+" src="https://img.shields.io/badge/Python-3.12%2B-2456CF?logo=python&amp;logoColor=white"></a>
  <a href="uv.lock"><img alt="依赖管理工具 uv" src="https://img.shields.io/badge/managed_by-uv-6454C7?logo=uv&amp;logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT 许可证" src="https://img.shields.io/badge/License-MIT-00877B"></a>
  <a href="https://github.com/curlyoung/curlyoungcodextemplate/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/curlyoung/curlyoungcodextemplate?style=social"></a>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#项目结构">项目结构</a> ·
  <a href="#实验记录">实验记录</a> ·
  <a href="AGENTS.md">智能体协作规范</a>
</p>

这是一个理工学科通用项目组织模板，用于构建可发表、可复现、可迭代、可审查的人工智能赋能理工学科基础设施级工程规范。

它摒弃了计算机行业项目架构的过多功能，将文档、数据、程序、结果、日志，用简单科学的方式组织在一起。这个模板用同一个任务名关联源码、配置、文档和结果，对 AI 辅助编程极其友好。计算机赋能的理工学科从业者使用它，能使项目组织方式简单且高效。

## 快速开始

1. 安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)，下载模板，将根目录重命名为你的项目名。
2. 打开 [pyproject.toml](pyproject.toml)，将 `[project]` 下的 `name` 从 `template` 改为实际项目名。
3. 在项目根目录运行以下命令，创建虚拟环境、同步依赖并检查 Python 版本。

   ```bash
   uv sync
   uv run python --version
   ```

4. 熟悉目录后，用自己的项目说明替换本页。把研究目标、参考资料、复现步骤和关键决策写入 `README.md`，供团队和智能体查阅。

首次配置后，将 `pyproject.toml`、`uv.lock` 和 `.python-version` 一起提交。其他人检出同一版本后，运行 `uv sync --locked` 即可按锁文件安装依赖。

## 项目结构

| 目录 | 用途 | 存放内容 |
| --- | --- | --- |
| [src/](src/) | 组织计算任务 | 任务脚本、YAML 参数、可复用模块和公共配置 |
| [tests/](tests/) | 验证模块行为 | 与模块对应的 pytest 测试 |
| [data/](data/) | 管理输入数据 | 外部资料、实验测量、仿真数据和处理后的数据集 |
| [docs/](docs/) | 记录研究过程 | 设计方案、任务结论和参考材料 |
| [result/](result/) | 保存运行产物 | 日志、环境信息、生效配置、指标和图表 |

[.gitignore](.gitignore) 默认忽略本地虚拟环境、`data/` 下的数据文件、`docs/reference/` 下的原始资料和 `result/` 下的运行产物。协作时，请在任务文档中写明数据来源和准备步骤。

<details>
<summary>查看完整目录与命名约定</summary>

```text
<repository root>/
├── .venv/
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
├── uv.lock
├── LICENSE
├── AGENTS.md
├── src/
│   ├── task<id>_<entry_name>.py
│   ├── task<id>_<entry_name>.yaml
│   ├── <entry_name>.py
│   ├── <entry_name>/
│   │   ├── __init__.py
│   │   └── <entry_name>.py
│   └── config/
│       └── <entry_name>.yaml
├── tests/
│   └── test_<entry_name>.py
├── data/
│   ├── external/
│   ├── experiment/
│   ├── simulation/
│   └── processed/
├── docs/
│   ├── <entry_name>.md
│   ├── task/
│   │   └── task<id>_<entry_name>.md
│   └── reference/
└── result/
    └── task<id>_<entry_name>/
        ├── logs/
        ├── metadata.yaml
        ├── resolvedconfig.yaml
        ├── metrics/
        │   ├── <entry_name>.csv
        │   └── <entry_name>.yaml
        └── figures/
            └── <entry_name>.png
```

将 `<id>` 替换为任务编号，`<entry_name>` 替换为描述任务或模块的名称。

</details>

## 实验记录

以一次信号滤波实验为例，四个位置共用任务名 `task01_signal_filter`。下表展示新建任务时的命名方式。

| 文件或目录 | 记录内容 |
| --- | --- |
| `docs/task/task01_signal_filter.md` | 实验目的、数据来源、评价方法和运行后的结论 |
| `src/task01_signal_filter.yaml` | 采样率、截止频率等实验参数 |
| `src/task01_signal_filter.py` | 读取配置、调用滤波模块、计算指标并保存结果 |
| `result/task01_signal_filter/` | 本次运行的环境、参数、日志与输出 |

### 准备数据与代码

- 将外部数据、实测数据和仿真输入分别放入 `data/external/`、`data/experiment/` 和 `data/simulation/`。处理后的数据集放入 `data/processed/`。
- 将滤波算法提取到 `src/signal_filter.py` 或同名包中。在源码里定义默认参数，把多个任务共用的 YAML 配置放入 `src/config/`。
- 在 `tests/test_signal_filter.py` 中验证滤波行为。需要临时文件时使用 pytest 的 `tmp_path`。

### 运行与复核

创建示例中的脚本、配置和测试后，在项目根目录执行以下命令。

```bash
uv run pytest tests/test_signal_filter.py
uv run python src/task01_signal_filter.py
```

任务脚本应按模块默认值、任务配置、运行时覆盖参数的顺序合并配置，后者优先。将以下产物写入对应的任务结果目录。

| 产物 | 用途 |
| --- | --- |
| `resolvedconfig.yaml` | 保存本次运行实际使用的完整参数 |
| `metadata.yaml` 和 `logs/` | 记录运行环境、执行过程和诊断信息 |
| `metrics/` | 用 CSV 保存表格指标，用 YAML 保存结构化指标 |
| `figures/` | 保存 PNG 图表 |

运行结束后，将结果、分析结论和执行备注追加到同名任务文档。例如，记录不同截止频率下的噪声衰减量，以及目标信号是否出现失真。

## 作者与许可

[科利杨 curlyoung](https://github.com/curlyoung) · [curlyoung@outlook.com](mailto:curlyoung@outlook.com) · [MIT License](LICENSE)

<details>
<summary>作者背景</summary>

- **涉及领域**　数学、通信、计算机、人工智能
- **教育背景**　北京邮电大学（电子科学与技术）、加泰罗尼亚理工大学（网络与电信系统）
- **工作履历**　某大厂至今。实习经历包括一流科技人工智能、诺基亚无线通信、南湖研究院光纤通信、航天研究院卫星通信。
- **资格证书**　信息系统项目管理师、数据库工程师、嵌入式系统工程师、专利代理师、注册会计师

</details>
