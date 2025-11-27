# Flux + Helm + GitHub GitOps 流程说明

本文档详细介绍了基于 Flux、Helm 和 GitHub 的 GitOps 工作流，专门针对包含前端（Next.js）、后端（Go）、Helm Charts 和 GitOps 配置的综合项目结构。

## 1. 项目组件与仓库结构

本项目采用多仓库或单体仓库（Monorepo）结构管理以下五个核心部分，命名规范要求所有可部署组件目录以 `fhg-` 前缀开头（`flux-helm-github-docs/` 作为独立的文档站点除外），因此并不包含一个名为 `flux-helm-github-docks` 的目录。

### 1.1 前端应用 (Frontend Application)
*   **技术栈**: Next.js
*   **职责**: 提供用户界面。
*   **构建产物**: Docker 镜像。

### 1.2 后端应用 (Backend Application)
*   **技术栈**: Go (Golang)
*   **职责**: 提供 API 服务和业务逻辑。
*   **构建产物**: Docker 镜像。
*   **文档**: 详见 [`fhg-backend/README.md`](../fhg-backend/README.md)，说明本地编译、测试命令以及 GitHub Actions 流程。

### 1.3 Helm Chart 仓库 (Helm Charts Repository)
*   **作用**: 存放应用通用的 Helm Chart 模板。
*   **职责**: 定义应用在 Kubernetes 中的部署标准（Deployment, Service, Ingress 等）。
*   **版本管理**: Chart 版本通常与应用版本解耦，独立发布。

### 1.4 GitOps 配置仓库 (GitOps Repository)
*   **作用**: 存放集群状态的声明式配置。
*   **职责**: 引用 Helm Chart，并为不同环境（Dev, Prod）提供具体的配置值（Values）。Flux 监听此仓库以同步集群状态。

### 1.5 项目文档 (Project Documentation)
*   **目录**: `flux-helm-github-docs/`
*   **作用**: 存放项目相关的技术文档、架构图和操作指南。
*   **发布**: 该目录配置为 GitHub Pages 的源，用于自动构建和发布在线文档站点。

---

## 2. 推荐目录结构

假设这是一个 Monorepo 结构（或者分为独立仓库），整体逻辑结构如下（所有核心代码目录以 `fhg-` 前缀开头）：

```text
flux-helm-github/
├── fhg-frontend/               # 1. 前端应用 (Next.js)
│   ├── src/
│   ├── package.json
│   └── Dockerfile
├── fhg-backend/                # 2. 后端应用 (Go)
│   ├── cmd/
│   ├── go.mod
│   └── Dockerfile
├── fhg-charts/                 # 3. Helm Charts
│   ├── fhg-frontend-chart/     # 前端通用 Chart
│   │   ├── Chart.yaml
│   │   └── templates/
│   └── fhg-backend-chart/      # 后端通用 Chart
│       ├── Chart.yaml
│       └── templates/
├── fhg-gitops-repo/            # 4. GitOps 配置 (同步集群状态)
│   ├── apps/
│   │   ├── base/
│   │   │   ├── frontend/        # 前端 Flux 定义
│   │   │   │   ├── release.yaml (HelmRelease)
│   │   │   │   └── repo.yaml    (HelmRepository)
│   │   │   └── backend/         # 后端 Flux 定义
│   │   │       ├── release.yaml
│   │   │       └── repo.yaml
│   │   │── overlays/           # 环境差异化配置
│   │   ├── dev/
│   │   │   ├── frontend-values.yaml # Dev 环境前端配置 (image tag, replicas)
│   │   │   └── backend-values.yaml  # Dev 环境后端配置
│   │   └── prod/
│   │       ├── frontend-values.yaml
│   │       └── backend-values.yaml
│   └── clusters/               # 集群入口
│       ├── dev/
│       └── prod/
└── flux-helm-github-docs/      # 5. 项目文档 (GitHub Pages)
    └── README.md
```

---

## 3. 交互流程图

下图展示了前端和后端并行开发，通过 CI/CD 流水线最终汇聚到 GitOps 仓库并部署到集群的流程。

```mermaid
sequenceDiagram
    autonumber
    participant Dev as 👨‍💻 Developer
    participant CodeRepo as 📦 Code Repo (FE/BE)
    participant CI as ⚙️ CI (GitHub Actions)
    participant Registry as 🐳 Image Registry
    participant ChartRepo as ☸️ Chart Repo
    participant GitOpsRepo as ⚙️ GitOps Repo
    participant Flux as 🔄 Flux (K8s)

    Note over Dev, Registry: 开发与构建阶段
    Dev->>CodeRepo: 提交代码 (Frontend/Backend)
    CodeRepo->>CI: 触发 CI Pipeline
    par Frontend CI
        CI->>CI: Build Next.js -> Docker Image
    and Backend CI
        CI->>CI: Build Go -> Docker Image
    end
    CI->>Registry: Push Docker Image (Tag: v1.0.x-sha)
    
    Note over CI, ChartRepo: Chart 发布 (可选/按需)
    opt Chart 变更
        CI->>ChartRepo: 打包并发布新版 Helm Chart
    end

    Note over CI, GitOpsRepo: 配置更新阶段
    CI->>GitOpsRepo: Checkout GitOps Repo
    CI->>GitOpsRepo: 修改 overlays/{env}/values.yaml 中的 image.tag
    CI->>GitOpsRepo: Commit & Push 变更

    Note over GitOpsRepo, Flux: 部署同步阶段
    loop 轮询/Webhook
        Flux->>GitOpsRepo: 检测到配置变更
    end
    Flux->>ChartRepo: 拉取 Helm Chart (如果 Chart 版本更新)
    Flux->>Registry: 拉取 Docker 镜像
    Flux->>Flux: Helm Upgrade 更新应用
    
    Note right of Flux: 集群状态已同步 ✅
```

## 4. 详细工作流说明

1.  **代码开发**:
    *   前端开发人员在 `fhg-frontend/` 目录工作。
    *   后端开发人员在 `fhg-backend/` 目录工作。
2.  **CI 流水线**:
    *   GitHub Actions 根据变更目录触发对应的 Workflow。
    *   **Frontend**: 构建 Next.js 应用，生成 Docker 镜像。
    *   **Backend**: 编译 Go 二进制文件，生成 Docker 镜像。
3.  **制品发布**:
    *   Docker 镜像推送到镜像仓库。
    *   推送新镜像后，及时更新 `fhg-charts/fhg-frontend-chart/values.yaml` 和 `fhg-charts/fhg-backend-chart/values.yaml` 中的 `image.tag`，以便 Helm Chart 与实际镜像保持一致。
    *   (如果修改了 Charts) Helm Chart 打包并发布到 Chart 仓库（可以是 OCI Registry 或 HTTP Server）。
4.  **GitOps 更新**:
    *   CI 任务成功后，自动修改 `fhg-gitops-repo/apps/overlays/<env>/<app>-values.yaml` 文件中的 `image.tag` 字段。
    *   将变更提交并推送到 `fhg-gitops-repo`。
5.  **Flux 同步**:
    *   Flux 发现 `fhg-gitops-repo` 的 commit 更新。
    *   根据 `HelmRelease` 的定义，Flux 获取最新的 Chart 和最新的 Values 配置。
    *   执行升级操作，将前端或后端的 Pod 更新到新版本。

## 5. 相关仓库地址

| 组件 | GitHub 仓库 |
| --- | --- |
| 项目文档 | https://github.com/liuyenhui/flux-helm-github-docs |
| 前端 (Next.js) | https://github.com/liuyenhui/fhg-frontend |
| 后端 (Go) | https://github.com/liuyenhui/fhg-backend |
| Helm Charts | https://github.com/liuyenhui/fhg-charts |
| GitOps 配置 | https://github.com/liuyenhui/fhg-gitops-repo |
