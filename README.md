```
作者：科利杨curlyoung
邮箱：curlyoung@outlook.com
涉及领域：数学、通信、计算机、人工智能
教育背景：北京邮电大学-电子科学与技术，加泰罗尼亚理工大学-网络与电信系统
工作履历：某大厂至今；实习(一流科技人工智能 诺基亚无线通信 南湖研究院光纤通信 航天研究院卫星通信)
资格证书：信息系统项目管理师、数据库工程师、嵌入式系统工程师；专利代理师、注册会计师
```

这是一个理工学科通用项目组织模板，用于构建可发表、可复现、可迭代、可审查的人工智能赋能理工学科基础设施级工程规范。它摒弃了计算机行业项目架构的过多功能，将文档、数据、程序、结果、日志，用简单科学的方式组织在一起，对AI辅助编程极其友好。计算机赋能的理工学科从业者使用它，能使项目组织方式简单且高效。

# 使用方法

1. 下载此项目，将顶层目录修改为你希望命名的项目名。
2. 将 `pyproject.toml` 中的项目名称修改为实际项目名。
3. 在项目根目录执行 `uv sync`，创建 Python 虚拟环境并安装依赖。
4. 理解项目结构的讲解后，将本文件中的内容删除，`README.md` 将被智能体用于写入你未来项目的记忆。

# 项目结构

本项目在 `uv init` 创建的项目结构基础上扩展而来。

```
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

`.gitignore` 是 git 的忽略规则文件，用于指定 git 应忽略的未跟踪文件和目录。

`.python-version` 用于指定项目使用的 python 解释器版本。

`pyproject.toml` 用于声明项目元数据、python 版本要求、依赖和工具配置。

`README.md` 用于智能体描述项目说明、参考链接、复现步骤等项目和用户对话相关的记忆。

`uv.lock` 由 uv 自动生成，用于锁定项目依赖的版本。

`AGENTS.md` 为智能体提供项目结构、开发流程和验证方式等方面的指导。

## `src/` 源码区

```
src/
├── task<id>_<entry_name>.py
├── task<id>_<entry_name>.yaml
├── <entry_name>.py
├── <entry_name>/
│   ├── __init__.py
│   └── <entry_name>.py
└── config/
    └── <entry_name>.yaml
```

**此区域设计目标：作为项目的统一任务入口，让模型、算法、逻辑实现为可组合、复用、测试的模块化系统。**

`src/` 目录下放置任务运行脚本与配置文件。`src/task<id>_<entry_name>.py` 调用功能源码，`src/task<id>_<entry_name>.yaml` 声明任务需求参数。

`src/<entry_name>.py` 和 `src/<entry_name>/` 为独立模块和源码目录。

`src/config/` 存放频繁复用的配置文件，默认配置于源码定义中指定。

任务执行时，将模块默认参数、任务配置和运行时覆盖参数合并，得到最终生效的完整配置，保存至 `result/task<id>_<entry_name>/resolvedconfig.yaml`。

## `tests/` 测试区

```
tests/
└── test_<entry_name>.py
```

**此区域设计目标：集中管理测试程序，独立验证源码模块。**

`tests/test_<entry_name>.py` 存放对应模块的测试程序。测试需要临时文件时，使用 pytest 提供的 `tmp_path`。

智能体执行代码修改或验证任务时，优先使用项目已有测试和开发工具链。根据任务需求选择单元测试、冒烟测试、回归测试等验证方式；对于复杂模块，可增加静态检查、覆盖率分析或性能测试。

## `data/` 数据区

```
data/
├── external/
├── experiment/
├── simulation/
└── processed/
```

**此区域设计目标：让项目数据与程序严格隔离。**`data/` 不纳入版本控制。

`data/external/` 放置由外部获取的源数据；

`data/experiment/` 放置由实验获取的源数据；

`data/simulation/` 放置由仿真获取的源数据；

`data/processed/` 放置由源数据处理后得到的派生数据，供项目直接读取和使用。

## `docs/` 文档区

```
docs/
├── <entry_name>.md
├── task/
│   └── task<id>_<entry_name>.md
└── reference/
```

**此区域设计目标：作为智能体和开发者理解项目与实施开发的依据。** `docs/reference/` 不纳入版本控制。

`docs/` 放置供智能体理解项目的 Markdown 文档。

`docs/task/` 放置任务文档 `task<id>_<entry_name>.md`，描述任务的设计方案，源码区同名任务脚本执行后，将结果、分析结论及相关记录追加至相应文档。

`docs/reference/` 放置未经加工的原始参考文档，用于开发者制定项目规划、编写任务文档。

## `result/` 结果区

```
result/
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

**此区域设计目标：存放各项任务的执行产物与诊断日志。**`result/` 不纳入版本控制。

`result/task<id>_<entry_name>/` 放置源码区同名任务脚本的执行产物。

`result/task<id>_<entry_name>/logs/` 放置任务运行日志。

`result/task<id>_<entry_name>/metadata.yaml` 记录任务运行环境信息。

`result/task<id>_<entry_name>/resolvedconfig.yaml` 记录任务生效的完整配置信息。

`result/task<id>_<entry_name>/metrics/` 放置数值产出，结构信息保存为 `<entry_name>.yaml` 文件，表格信息保存为 `<entry_name>.csv` 文件。

`result/task<id>_<entry_name>/figures/` 放置图片产出。
