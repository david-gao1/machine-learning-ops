# MLOps 实战学习路线图与进度追踪 (Lean-MLOps)

> **目标**：通过亲手搭建一个极简但功能全面的 MLOps 平台，打通从数据管理到模型部署的全链路，建立“工程严谨性”与“自动化哲学”的深度认知。

**项目路径**：`/Users/lianggao/MyWorkSpace/001-360/personal/machine-learning-ops/lean-mlops-project`

---

## 🏗️ 核心技术栈 (The Lean-MLOps Stack)

| 维度 | 工具选择 | 核心价值 |
| :--- | :--- | :--- |
| **流程编排** | `Makefile` | 将零散的命令工程化，建立“脚本即接口”的认知 |
| **环境隔离** | `Docker` | 实现不可变基础设施，解决“在我机器上能跑”的问题 |
| **数据 Ops** | `DVC` | 数据与代码解耦，实现数据集的版本化管理 |
| **实验/模型管理** | `MLflow` | 追踪每一组超参数、指标和模型工件 |
| **自动化建模** | `Optuna` | 实现 HPO 自动化，落地“AI for AI”理念 |
| **CI/CD** | `GitHub Actions` | 自动化测试与持续交付镜像 |
| **模型服务化** | `FastAPI` | 将模型封装为标准的 REST API 接口 |

---

## 📅 实战阶段与进度追踪

### 阶段一：软件工程化基础 (Day 1-2)
- [x] **项目骨架搭建**：创建 `data/`, `models/`, `src/`, `tests/` 目录。
- [x] **Makefile 驱动**：编写包含 `install`, `lint`, `test`, `format` 的 Makefile。
- [ ] **CI 基础版**：配置 GitHub Actions，实现 Push 代码后自动运行 Lint 检查。
- **进度状态**：✅ COMPLETE

### 阶段二：打通 DataOps 管道 (Day 3-4)
- [x] **DVC 初始化**：配置本地/远程存储，将原始数据集纳入版本管理。
- [x] **数据与代码关联**：练习修改数据、更新 `.dvc` 文件并提交 Git 变更。
- **进度状态**：✅ COMPLETE

### 阶段三：实验追踪与 AutoML (Day 5-7)
- [x] **MLflow 环境搭建**：启动本地 MLflow Tracking Server。
- [x] **自动调参集成**：使用 Optuna 编写训练脚本，自动搜索最优参数并记录到 MLflow。
- [x] **模型注册**：实现训练完成后，自动将表现最优的模型标记为 `Production` 候选。
- **进度状态**：✅ COMPLETE (All trials finished & Model registered)

### 阶段四：服务化与容器化 (Day 8-10)
- [ ] **API 开发**：使用 FastAPI 编写推理服务，包含加载模型和预测接口。
- [ ] **Dockerfile 烘焙**：编写生产级 Dockerfile，包含环境、代码与预加载模型。
- [ ] **本地验证**：使用 `docker-compose` 启动服务并进行模拟调用。
- **进度状态**：⏳ PENDING

### 阶段五：全链路集成与回滚测试 (Day 11-14)
- [ ] **CD 自动化**：配置 GitHub Actions 自动构建 Docker 镜像并推送。
- [ ] **压力与健康检查**：编写测试脚本验证 API 在高并发下的响应延迟。
- [ ] **回滚实战**：模拟模型异常，演练在 1 分钟内回滚到上一个稳定版本的模型与代码。
- **进度状态**：⏳ PENDING

---

## 🎯 学习心得与认知笔记

*在此记录你在实践过程中对 MLOps 核心理念的感悟：*

1.  **关于改善 (Kaizen)**: [记录中...]
2.  **关于自动化 (AI for AI)**: 让机器去寻找模型最优解，工程师专注于定义搜索空间，实现从“操作员”到“架构师”的思维跃迁。
3.  **关于技术民主化**: [记录中...]

---

## 🛠️ 下一步行动计划

1.  **服务化开发**：在 `src/main.py` 中编写 FastAPI 推理服务。
2.  **镜像烘焙**：编写 `Dockerfile` 并验证本地运行。
3.  **模型拉取逻辑**：实现从 MLflow Model Registry 自动加载最新生产模型。

---
**注**：本计划结合《Practical MLOps》与《深入理解Auto ML和Auto DL》精髓设计。
