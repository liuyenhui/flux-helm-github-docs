# Flux Helm GitHub 功能对话脚本

本文根据项目内自有 Markdown 文档整理，覆盖前端、后端、Helm Chart、GitOps、IaC、Proxmox、Aliyun、V2Ray 代理、Flux 排错与安全配置等功能场景。已排除 `node_modules/` 与 `.terraform/` 中的第三方依赖文档。

## 1. 项目整体结构

**适用场景**：用户第一次接触项目，需要快速理解每个仓库或目录的职责。

**用户**：这个项目到底由哪些部分组成？

**助手**：这是一个 Flux + Helm + GitHub Actions 的 GitOps 示例栈，核心目录都以 `fhg-` 开头：`fhg-frontend/` 是 Next.js 前端，`fhg-backend/` 是 Go API 服务，`fhg-charts/` 存放 Helm Chart，`fhg-gitops-repo/` 保存集群声明式配置，`fhg-iac/` 用 OpenTofu 管理 Proxmox 和 Aliyun 基础设施，`flux-helm-github-docs/` 是项目文档站。

**用户**：部署链路是怎么串起来的？

**助手**：开发者提交前端或后端代码后，GitHub Actions 构建多架构 Docker 镜像并推送到 GHCR；流水线再通知 `fhg-charts` 更新 Chart 版本和默认 `image.tag`；Flux 在集群里监听 GitOps/Chart 变化，自动执行 Helm Upgrade。

## 2. 前端应用本地开发

**适用场景**：用户要启动或构建 `fhg-frontend`。

**用户**：前端怎么在本地跑起来？

**助手**：进入 `fhg-frontend/`，先安装依赖，再启动开发服务：

```bash
npm install
npm run dev
```

**用户**：上线前应该用什么命令确认能构建？

**助手**：执行生产构建和启动命令：

```bash
npm run build
npm run start
```

CI 里也会执行 `npm run build`，确保 Next.js 应用可以成功编译。

## 3. 后端 Go 服务本地验证

**适用场景**：用户修改了 `fhg-backend`，需要确认服务能编译和测试通过。

**用户**：后端服务在哪个入口启动？

**助手**：后端是 Go API 服务，入口在 `fhg-backend/cmd/server`，默认监听 `:8080`，用于响应健康检查和 API 请求。

**用户**：我改完后端，应该先跑哪些命令？

**助手**：进入 `fhg-backend/` 后执行：

```bash
go test ./...
go build ./cmd/server
```

这两步对应本地测试和生成 CI 会打进 Docker 镜像的二进制文件。

## 4. 前端 CI/CD 发布

**适用场景**：用户想确认前端 push 后如何自动发布。

**用户**：前端推到 `main` 后会自动部署吗？

**助手**：会触发 `Publish Frontend Release` 工作流。它会构建 Next.js 应用，基于 Git Tag 计算新版本号，用 Buildx 构建 `linux/amd64` 和 `linux/arm64` 镜像，并推送到 `ghcr.io/liuyenhui/fhg-frontend`。

**用户**：前端镜像推送后 Chart 怎么更新？

**助手**：前端流水线会使用 `CHARTS_REPO_TOKEN` 触发 `fhg-charts` 仓库，更新 `fhg-frontend-chart` 的 Chart 版本和默认 `image.tag`，然后发布新的 OCI Helm Chart。

## 5. 后端 CI/CD 发布

**适用场景**：用户想确认后端自动发布流程。

**用户**：后端 CI 跟前端有什么区别？

**助手**：后端工作流名是 `Publish Backend Release`。它先执行 `go test ./...`，再计算语义化版本，使用 Buildx 构建多架构镜像并推送到 `ghcr.io/liuyenhui/fhg-backend`，最后通过 `CHARTS_REPO_TOKEN` 通知 `fhg-charts` 更新后端 Chart。

**用户**：要让这个自动化生效，需要配置什么 Secret？

**助手**：前端和后端仓库都需要在 GitHub Actions Secrets 中配置 `CHARTS_REPO_TOKEN`，该 PAT 需要 `repo` 和 `workflow` 权限，用于触发 Chart 仓库同步。

## 6. Chart-Driven 镜像版本策略

**适用场景**：用户不确定镜像 tag 应该写在 Chart 还是 GitOps values。

**用户**：GitOps 仓库里的 values 要不要写死 `image.tag`？

**助手**：当前文档采用 Chart-Driven 策略，GitOps 仓库的环境 values 不应硬编码 `image.tag`，否则会覆盖 Chart 默认值，导致 Flux 检测到新 Chart 后仍使用旧镜像。

**用户**：那新镜像版本从哪里来？

**助手**：CI 构建镜像后，Chart 仓库工作流会把 Chart 的默认 `values.yaml` 更新为新镜像 tag，并发布新版 Chart。Flux 检测到 Chart 更新后拉取新 Chart，用 Chart 内置的 tag 升级应用。

## 7. GitOps 配置仓库

**适用场景**：用户需要理解 `fhg-gitops-repo` 的职责和目录。

**用户**：`fhg-gitops-repo` 主要管什么？

**助手**：它保存集群的理想状态：`apps/base/` 里声明前端和后端的 `HelmRepository`、`HelmRelease`，`apps/overlays/` 管理环境差异配置，`clusters/dev/` 或 `clusters/prod/` 是 Flux/Kustomize 的集群入口。

**用户**：我改了 `apps/` 下的配置后，部署怎么生效？

**助手**：提交到 GitOps 仓库后，集群内的 Flux `source-controller` 会检测 Git 变化，`kustomize-controller` 和 `helm-controller` 会把集群状态对齐到仓库配置。

## 8. GHCR OCI Chart 认证

**适用场景**：Flux 拉取私有或受限 GHCR Helm Chart 失败。

**用户**：Flux 拉 GHCR Chart 报 `401 Unauthorized`，怎么处理？

**助手**：需要创建具备 `read:packages` 权限的 GitHub PAT，然后在 `flux-system` 命名空间创建 docker-registry secret：

```bash
kubectl create secret docker-registry ghcr-auth \
  --docker-server=ghcr.io \
  --docker-username=<GITHUB_USER> \
  --docker-password=<GITHUB_TOKEN> \
  -n flux-system
```

**用户**：Secret 创建完还要改哪里？

**助手**：在对应 `HelmRepository` 的 `spec.secretRef` 中引用：

```yaml
secretRef:
  name: ghcr-auth
```

## 9. ConfigMap Values 名称问题

**适用场景**：HelmRelease 通过 `valuesFrom` 引用 Kustomize 生成的 ConfigMap。

**用户**：`HelmRelease` 报 `configmaps "fhg-backend-values" not found`，但我明明生成了 ConfigMap。

**助手**：Kustomize 默认会给 `configMapGenerator` 生成的 ConfigMap 加内容哈希后缀，例如 `fhg-backend-values-xh5s1`，而 `valuesFrom` 通常按静态名称查找，所以会找不到。

**用户**：怎么固定名字？

**助手**：在 `configMapGenerator` 里加 `disableNameSuffixHash: true`：

```yaml
configMapGenerator:
  - name: fhg-backend-values
    namespace: api
    files:
      - values.yaml=../../apps/overlays/dev/backend-values.yaml
    options:
      disableNameSuffixHash: true
```

## 10. Flux 代理与 NO_PROXY

**适用场景**：国内或企业内网里 Flux 访问 GitHub/OCI 出错，同时内部 Service 调用异常。

**用户**：我给 Flux 配了全局代理后，`kustomize-controller` 反而访问不了 `source-controller`，这是为什么？

**助手**：全局 `HTTP_PROXY` 会把 Kubernetes 集群内部流量也导到代理服务器，导致 `.svc`、Service CIDR、Pod CIDR 的访问失败。需要精确配置 `NO_PROXY`，包含 `10.42.0.0/16`、`10.43.0.0/16`、`.svc`、`.svc.cluster.local` 等内部地址。

**用户**：如果 `kustomize-controller` 不需要代理，怎么移除？

**助手**：可以直接删除它的代理环境变量：

```bash
kubectl set env deployment/kustomize-controller -n flux-system HTTP_PROXY- HTTPS_PROXY- ALL_PROXY- NO_PROXY-
```

## 11. Proxmox K3s 部署全流程

**适用场景**：用户要用 OpenTofu 在 Proxmox 上创建 Debian 12 + K3s 集群。

**用户**：Proxmox 这套部署分几步？

**助手**：整体分为四段：先创建 Debian 模板，再创建 Proxy VM 并部署 v2ray，然后创建 K3s Master/Agent，最后获取 kubeconfig、安装 FluxCD 并同步 GitOps。

**用户**：执行前需要准备什么？

**助手**：需要安装 OpenTofu，复制 `.env.local` 为 `.env` 并填入 Proxmox API Token、SSH Key、K3s Token、固定 MAC、Proxy 镜像等，还要在路由器上给 Master 和 Proxy 的 MAC 做 DHCP 保留。

## 12. Proxmox 分阶段部署

**适用场景**：用户希望先验证 VM/kubeconfig，再部署 V2Ray 与 Flux。

**用户**：我不想一次性跑完整部署，能不能分阶段？

**助手**：可以。第一阶段只创建 Master/Agent 并拉取 kubeconfig：

```bash
set -a && source .env && set +a
tofu apply -auto-approve \
  -target=proxmox_virtual_environment_vm.k3s_master \
  -target=proxmox_virtual_environment_vm.k3s_agent \
  -target=null_resource.fetch_kubeconfig
```

**用户**：第二阶段做什么？

**助手**：确认 kubeconfig 正常后，再部署离线镜像、V2Ray、Flux，并且不要再触碰 VM，避免 `ide2 hotplug` 之类的 Proxmox 问题：

```bash
tofu apply -auto-approve \
  -target=null_resource.airgap_preload \
  -target=kubernetes_namespace.proxy_system \
  -target=kubernetes_config_map.v2ray_config \
  -target=kubernetes_deployment.v2ray_proxy \
  -target=kubernetes_service.v2ray_proxy \
  -target=flux_bootstrap_git.this \
  -target=null_resource.configure_flux_proxy
```

## 13. Proxmox Pending Changes

**适用场景**：用户修改 CPU/内存后，OpenTofu 显示成功但 VM 里没变。

**用户**：`tofu apply` 成功了，为什么 Proxmox 里的 CPU/内存还是旧的？

**助手**：Proxmox 对 CPU/内存修改常会进入 Pending Changes，需要完整 Stop 再 Start 才会应用。仅靠重启或 provider 的 `reboot_after_update` 不一定能真正让新配置生效。

**用户**：应该怎么确认和处理？

**助手**：去 Proxmox WebUI 查看该 VM 配置是否有黄色 Pending Changes 提示；如果有，执行 Shutdown 或 Stop，然后再 Start。后续建议把 CPU/内存放到 `vars.tf` 变量里，避免硬编码漂移。

## 14. Cloud-Init YAML 冒号问题

**适用场景**：Cloud-Init `runcmd` 报 `Unable to shellify type 'dict'`。

**用户**：Cloud-Init 报 `Expected list, string, tuple. Got dict`，问题在哪？

**助手**：典型原因是 `runcmd` 里的命令包含 `token: xxx`，YAML 把冒号后空格解析成键值对。例如这行会出问题：

```yaml
- echo "token: ${k3s_token}" > /etc/rancher/k3s/config.yaml
```

**用户**：怎么改？

**助手**：把整条命令作为字符串包起来：

```yaml
- 'echo "token: ${k3s_token}" > /etc/rancher/k3s/config.yaml'
```

同时可以显式启动 `qemu-guest-agent`，避免后续 IP 获取或状态检查失败。

## 15. Aliyun K3s 集群创建

**适用场景**：用户要在阿里云上创建最小化 K3s 集群。

**用户**：Aliyun 目录会创建哪些资源？

**助手**：它会创建 master 和 agent 的 VPC/VSwitch、安全组、SSH Key Pair、ECS 实例，并通过 Cloud-Init 安装 K3s。默认 master 在香港，agent 在广州，master 提供公网 K3s API 和 registry:2 镜像代理。

**用户**：使用前要准备哪些环境变量？

**助手**：至少要准备 `.env`，写入 `TF_VAR_access_key_id`、`TF_VAR_access_key_secret`、`TF_VAR_k3s_token`，并确认 SSH 公私钥路径可用。之后执行：

```bash
export $(cat .env | xargs)
tofu init
tofu fmt -recursive
tofu validate
tofu plan
tofu apply
```

## 16. Kubeconfig 获取与集群验证

**适用场景**：用户需要连接 OpenTofu 创建的 K3s 集群。

**用户**：Proxmox 集群的 kubeconfig 默认在哪里？

**助手**：主文档里默认路径是 `~/.kube/bpg-debian12-master.yaml`，Proxmox README 也示例了 `~/.kube/k3s-proxmox`。实际以 `.env` 里的 `TF_VAR_kubeconfig_path` 或当前配置为准。

**用户**：拿到 kubeconfig 后怎么验证？

**助手**：先导出 kubeconfig，再检查节点、Pod 和 Flux 资源：

```bash
export KUBECONFIG=~/.kube/bpg-debian12-master.yaml
kubectl get nodes
kubectl get pods -A
kubectl get kustomizations -A
```

## 17. V2Ray 代理部署

**适用场景**：集群需要通过代理访问 GitHub、GHCR 或外部镜像源。

**用户**：V2Ray 代理怎么部署到 K3s？

**助手**：进入 `fhg-iac/k8s-manifests/v2ray-proxy/`，先复制本地配置，再构建上传镜像并应用资源：

```bash
cp 01-configmap.yaml.template 01-configmap.yaml.local
chmod +x build-and-upload.sh
./build-and-upload.sh
kubectl apply -f 00-namespace.yaml -f 01-configmap.yaml.local -f 02-deployment.yaml
```

**用户**：怎么确认代理可用？

**助手**：检查 Pod、日志和 Service，再从集群内通过 HTTP_PROXY 请求 GitHub：

```bash
kubectl get pods -n proxy-system
kubectl logs -n proxy-system -l app=v2ray-proxy
kubectl get svc -n proxy-system
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -- \
  sh -c "http_proxy=http://v2ray-proxy.proxy-system:1087 curl -I https://github.com"
```

## 18. V2Ray 配置安全

**适用场景**：用户要填写 V2Ray 连接信息并避免泄露。

**用户**：V2Ray 配置里哪些字段必须替换？

**助手**：`YOUR_SERVER_ADDRESS` 替换成服务器地址，`YOUR_UUID_HERE` 替换成用户 UUID，`YOUR_PATH_HERE` 替换成 WebSocket 路径。`serverName` 和 headers 里的 host 通常与服务器域名一致。

**用户**：这些配置能提交到 Git 吗？

**助手**：不能提交实际配置。`01-configmap.yaml.template` 可以提交，`01-configmap.yaml.local` 包含敏感信息，应该留在本地并被 `.gitignore` 排除。UUID 和 WebSocket 路径也建议定期轮换。

## 19. Secrets 与状态文件安全

**适用场景**：用户准备提交 IaC 或 GitOps 变更前做安全检查。

**用户**：哪些文件一定不能提交？

**助手**：不要提交 `.env`、`*.tfvars`、`.terraform/`、`terraform.tfstate*`、真实 kubeconfig、实际 V2Ray 配置、GitHub PAT、Aliyun AK/SK、Proxmox API Token 和 K3s Token。Terraform/OpenTofu state 里也可能包含凭据，应放在安全后端或仅本地保管。

**用户**：PR 里应该说明什么？

**助手**：说明变更意图、影响范围、是否涉及网络或实例数量变化，并附上 `tofu validate` 和 `tofu plan` 结果；如果修改 Cloud-Init，要特别确认渲染后的 user-data 仍是合法 YAML。

## 20. 常见故障定位入口

**适用场景**：用户不知道从哪里开始排查。

**用户**：Flux 没有同步应用，我第一步看哪里？

**助手**：先看 Flux 资源状态：

```bash
kubectl get kustomizations -A
kubectl get helmreleases -A
kubectl get pods -n flux-system
```

如果是 GitHub/GHCR 访问失败，再检查 `source-controller` 代理、`NO_PROXY`、GHCR Secret 和 HelmRepository 状态。

**用户**：Proxmox VM 创建了但拿不到 IP 呢？

**助手**：优先检查 Cloud-Init 是否执行、`qemu-guest-agent` 是否启动、路由器 DHCP 保留是否匹配固定 MAC，以及 Proxy VM 是否先于 Master/Agent 可用。
