# Flux + Helm + GitHub GitOps 流程说明

本文档详细介绍了基于 Flux、Helm 和 GitHub 的 GitOps 工作流，专门针对包含前端（Next.js）、后端（Go）、Helm Charts 和 GitOps 配置的综合项目结构。

## 1. 项目组件与仓库结构

本项目采用多仓库或单体仓库（Monorepo）结构管理以下核心部分，命名规范要求所有可部署组件目录以 `fhg-` 前缀开头（`flux-helm-github-docs/` 作为独立的文档站点除外）。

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

### 1.6 基础设施即代码 (Infrastructure as Code)
*   **目录**: `fhg-iac/`
*   **技术栈**: Terraform / OpenTofu
*   **作用**: 管理底层基础设施（如 Proxmox VM、Aliyun 资源）以及 Kubernetes 集群的初始化。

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
├── fhg-iac/                    # 6. 基础设施 (Terraform/OpenTofu)
│   ├── proxmox/                # Proxmox 环境配置
│   ├── aliyun/                 # Aliyun 环境配置
│   └── k8s-manifests/          # 基础 K8s 资源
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

## 3.1 功能对话脚本

已根据项目内自有 Markdown 文档整理了一份面向演示、培训和智能助手问答的功能对话脚本，覆盖前端、后端、GitOps、IaC、Proxmox、Aliyun、Flux 代理、GHCR 认证和 V2Ray 排错等场景。

详见：[Flux Helm GitHub 功能对话脚本](./feature-dialogues.md)

## 4. 详细工作流说明 (Chart-Driven Strategy)

1.  **代码开发**:
    *   前端开发人员在 `fhg-frontend/` 目录工作。
    *   后端开发人员在 `fhg-backend/` 目录工作。
2.  **CI 流水线 (Build & Publish)**:
    *   GitHub Actions 根据变更目录触发对应的 Workflow (e.g., `docker-publish.yml`)。
    *   **构建**: 编译应用并生成 Docker 镜像，推送到 GHCR (Tag: `vX.Y.Z` & `latest`)。
    *   **触发**: CI 完成后，自动触发 Chart 仓库的 Workflow (`package-chart.yml`)。
3.  **Chart 发布 (Version Control)**:
    *   Chart 仓库的 Workflow 接收到触发，更新 `Chart.yaml` 版本和 `values.yaml` 中的 `image.tag` 为新构建的 Docker Tag。
    *   打包 Helm Chart 并推送到 OCI Registry。
4.  **Flux 同步 (Deployment)**:
    *   Flux 的 `HelmRepository` 检测到新版本的 Chart (因为我们使用了 `version: '*'` 或特定的版本范围)。
    *   Flux 下载新 Chart，其中包含了默认的 image tag。
    *   **关键点**: GitOps 仓库 (`fhg-gitops-repo`) 中的 `overlays/{env}/values.yaml` **不应**硬编码 `image.tag`，否则会覆盖 Chart 的更新。
    *   Flux 执行 `HelmUpgrade`，应用平滑升级。

## 5. 相关仓库地址

| 组件 | GitHub 仓库 |
| --- | --- |
| 项目文档 | https://github.com/liuyenhui/flux-helm-github-docs |
| 前端 (Next.js) | https://github.com/liuyenhui/fhg-frontend |
| 后端 (Go) | https://github.com/liuyenhui/fhg-backend |
| Helm Charts | https://github.com/liuyenhui/fhg-charts |
| GitOps 配置 | https://github.com/liuyenhui/fhg-gitops-repo |
| 基础设施 (IaC) | https://github.com/liuyenhui/fhg-iac |

---

## 6. 实战部署与排错指南 (Deployment & Troubleshooting)

本节记录了在实际部署过程中遇到的关键问题及其解决方案，作为后续运维的标准参考。

### 6.1 Flux 组件的网络代理配置 (Proxy Configuration)
在受限网络环境（如国内或企业内网）使用 Proxy 时，极易出现内部 DNS/Service 中断的问题。

*   **症状**: `kustomize-controller` 报错 `failed to download archive ... 503 Service Unavailable` 或 `Connection refused`，无法访问同节点的 `source-controller`。
*   **原因**: 全局 `HTTP_PROXY` 环境变量导流了 Kubernetes 集群内部流量 (Service CIDR / Pod CIDR)，导致组件间通信去往代理服务器而失败。
*   **解决方案**:
    1.  **精确配置 NO_PROXY**: 必须包含 Pod 网段 (`10.42.0.0/16`) 和 Service 网段 (`10.43.0.0/16`)，以及 `.svc`, `.svc.cluster.local`。
    2.  **移除不必要的 Proxy**: `kustomize-controller` 和 `helm-controller` 主要在集群内部工作，通常**不需要**配置 Proxy（除非通过 HTTP 拉取外部资源）。
    3.  **操作命令**:
        ```bash
        # 移除 kustomize-controller 的代理设置
        kubectl set env deployment/kustomize-controller -n flux-system HTTP_PROXY- HTTPS_PROXY- ALL_PROXY- NO_PROXY-
        ```

### 6.2 GHCR OCI 仓库认证 (GHCR Authentication)
Flux 拉取存储在 GitHub Container Registry (GHCR) 的私有或受限 Helm Chart 时，必须配置认证。

*   **症状**: `HelmRepository` 或 `HelmRelease` 报错 `401 Unauthorized` 或 `failed to resolve reference ... not found`。
*   **配置步骤**:
    1.  **创建 Token**: 使用具有 `read:packages` 权限的 GitHub PAT (Personal Access Token)。
    2.  **创建 Secret**:
        ```bash
        kubectl create secret docker-registry ghcr-auth \
          --docker-server=ghcr.io \
          --docker-username=<GITHUB_USER> \
          --docker-password=<GITHUB_TOKEN> \
          -n flux-system
        ```
    3.  **关联 Secret**: 在 `repo.yaml` 中添加 `secretRef`。
        ```yaml
        apiVersion: source.toolkit.fluxcd.io/v1beta2
        kind: HelmRepository
        spec:
          type: oci
          url: oci://ghcr.io/liuyenhui/fhg-backend-chart
          secretRef:
            name: ghcr-auth
        ```

### 6.3 ConfigMap 生成与命名策略 (ConfigMap Generation)
使用 Kustomize 管理 Values 文件时，需注意 ConfigMap 的命名变换。

*   **症状**: `HelmRelease` 报错 `configmaps "fhg-backend-values" not found`。
*   **原因**: Kustomize 默认会为生成的 ConfigMap 添加内容哈希后缀（如 `fhg-backend-values-xh5s1...`），而 `HelmRelease` 中的 `valuesFrom` 引用通常通过静态名称查找。
*   **解决方案**: 在 `kustomization.yaml` 的 `configMapGenerator` 中禁用 Hash 后缀。
    ```yaml
    # clusters/dev/kustomization.yaml
    configMapGenerator:
      - name: fhg-backend-values
        namespace: api
        files:
          - values.yaml=../../apps/overlays/dev/backend-values.yaml
        options:
          disableNameSuffixHash: true  # <--- 关键配置
    ```

### 6.4 镜像版本管理策略 (Image Tag Strategy)
本架构采用 **Chart-Driven** 的更新策略。

*   **原则**: GitOps 仓库 (`fhg-gitops-repo`) 的 `values.yaml` **不应**包含 `image.tag`。
*   **流程**:
    1.  CI 构建新镜像 `v1.0.1`。
    2.  CI 自动更新 Chart 的 `values.yaml` 默认值为 `tag: v1.0.1` 并发布新 Chart `1.0.1`。
    3.  Flux 检测到 Chart 更新，自动升级，并使用 Chart 内置的新 tag。
### 6.5 Proxmox VM 配置更新生效 (Pending Changes)
在修改 VM 的 CPU 或内存配置后，即使 Terraform/OpenTofu 运行成功，配置在 Proxmox 中也可能不会立即生效。

*   **症状**: `tofu apply` 提示变更成功，但 VM 内部看到的资源或 Proxmox Summary 面板显示的依然是旧配置。
*   **原因**: Proxmox 对于 CPU/内存的修改通常作为 "Pending changes" 存在，需要 VM 进行完整的电源周期（Stop \u0026 Start）才能应用。尽管 provider 配置了 `reboot_after_update: true`，但如果 QEMU Guest Agent 未能触发物理重启，配置将一直挂起。
*   **解决方案**:
    1.  检查 Proxmox WebUI 中该 VM 的配置，确认为黄色提示的 "Pending changes"。
    2.  手动执行 **Shutdown** (或 Stop) 后再执行 **Start**。
    3.  建议在 `vars.tf` 中将 CPU/内存提取为变量，避免硬编码，并确保配置一致性。

---

## 7. 集群连接指南 (Connecting to the Cluster)

OpenTofu 在部署完成后会自动从 Master 节点获取 `kubeconfig` 并保存到本地。

### 7.1 获取访问权限
默认情况下，`kubeconfig` 文件会保存在：
`~/.kube/bpg-debian12-master.yaml`

### 7.2 切换环境
使用以下命令在本地终端中切换到新创建的集群：

```bash
export KUBECONFIG=~/.kube/bpg-debian12-master.yaml
```

### 7.3 验证连接
运行以下命令检查集群状态：

```bash
# 查看节点状态
kubectl get nodes

# 查看所有 Namespace 的 Pod 状态
kubectl get pods -A

# 查看 Flux 管理的应用状态
kubectl get kustomizations -A
```
