# 云原生安全


# 5天云原生与云安全速成计划表

## 目标
在5天内掌握云安全与云原生安全的核心概念、常见风险及防护思路，能够结合自身代码审计经验，在面试中展现出“快速迁移、实战落地”的能力。

## 学习建议
- **每天2-3小时**，按分类顺序学习  
- **动手实践**：使用 kind 搭建本地 K8s 环境，配合 Kubernetes Goat 进行实验  
- **结合自身优势**：每学一个知识点，思考“如果用代码审计视角，我会关注什么”

---

## 第1天：云安全基础 & 云原生概念

| 知识点分类 | 具体知识点 | 应用场景 | 解决的问题 | 学习资源 |
|-----------|-----------|---------|-----------|---------|
| 云安全模型 | 共享责任模型 | 明确云服务商与用户的安全职责边界 | 避免因职责不清导致的安全遗漏 | [AWS 共享责任模型](https://aws.amazon.com/compliance/shared-responsibility-model/)（中文） |
| IAM 与访问控制 | 最小权限原则、角色授权、临时凭证 | 云资源权限管理、避免权限滥用 | 防止身份冒用、权限过大导致的数据泄露 | [IAM 最佳实践](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)（AWS，但有普适性） |
| 网络隔离 | VPC、安全组、ACL、WAF | 云上网络架构设计、边界防护 | 隔离不同环境、防止横向移动 | [VPC 安全设计](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Security.html) |
| 云上常见攻击 | 凭证泄露、SSRF、Bucket 遍历 | 云环境渗透测试、安全审计 | 识别云上典型风险 | [云安全 Top 10](https://www.cloudsecurityalliance.org/research/cloud-security-trends/)（CSA） |

---

## 第2天：容器安全

| 知识点分类 | 具体知识点 | 应用场景 | 解决的问题 | 学习资源 |
|-----------|-----------|---------|-----------|---------|
| 镜像安全 | 基础镜像漏洞、依赖库扫描、镜像签名 | CI/CD 阶段阻断不安全镜像 | 防止漏洞进入生产环境 | [Trivy 官方文档](https://trivy.dev/) |
| 容器运行时安全 | 特权容器、root 运行、capabilities 配置 | Pod 安全配置（Pod Security Standards） | 降低容器逃逸风险 | [K8s Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) |
| 容器逃逸 | 敏感挂载（hostPath）、特权模式、docker.sock 挂载 | 容器攻防演练、安全加固 | 理解攻击者如何突破容器 | [容器逃逸技术与防御](https://blog.aquasec.com/container-escape) |
| 容器安全工具 | Falco（运行时安全）、Clair（镜像扫描） | 容器环境异常行为监控、合规检查 | 实时检测入侵行为 | [Falco 快速入门](https://falco.org/docs/getting-started/) |

---

## 第3天：Kubernetes 安全（核心）

| 知识点分类 | 具体知识点 | 应用场景 | 解决的问题 | 学习资源 |
|-----------|-----------|---------|-----------|---------|
| API Server 安全 | 匿名访问、RBAC 配置、审计日志 | K8s 集群基线加固 | 防止未授权访问 API Server | [K8s API Server 安全](https://kubernetes.io/docs/concepts/security/api-server-security/) |
| RBAC 审计 | ServiceAccount 权限、RoleBinding 配置 | 权限最小化设计、权限滥用检测 | 避免过度授权导致横向移动 | [K8s RBAC 最佳实践](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) |
| 网络隔离 | Network Policy 配置、服务网格 mTLS | 微服务间访问控制 | 限制 Pod 间非法通信 | [Network Policy 示例](https://kubernetes.io/docs/concepts/services-networking/network-policies/) |
| 准入控制 | OPA/Gatekeeper、Kyverno | 强制安全策略（如禁止特权容器） | 确保部署的 Pod 符合安全基线 | [OPA Gatekeeper 入门](https://open-policy-agent.github.io/gatekeeper/website/docs/) |
| 常见攻击 | 滥用权限的 ServiceAccount、API Server 未授权访问、etcd 未加密 | 红蓝演练、漏洞挖掘 | 理解 K8s 集群薄弱点 | [Kubernetes 安全攻防指南](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Kubernetes_Security_Cheat_Sheet.md) |

---

## 第4天：CI/CD 安全 & DevSecOps

| 知识点分类 | 具体知识点 | 应用场景 | 解决的问题 | 学习资源 |
|-----------|-----------|---------|-----------|---------|
| SAST/DAST 集成 | 将安全扫描嵌入 GitLab CI/Jenkins | 自动化安全测试 | 左移安全，快速发现代码缺陷 | [GitLab 安全扫描](https://docs.gitlab.com/ee/user/application_security/) |
| 镜像扫描集成 | Trivy 与 Harbor 对接 | 镜像仓库漏洞阻断 | 防止高危镜像部署 | [Harbor 漏洞扫描](https://goharbor.io/docs/2.10.0/administration/vulnerability-scanning/) |
| IaC 安全扫描 | Checkov、tfsec | K8s YAML、Terraform 代码扫描 | 避免基础设施配置缺陷 | [Checkov 入门](https://www.checkov.io/) |
| 供应链安全 | SBOM、SLSA 框架 | 组件依赖管理、供应链攻击防护 | 提升软件供应链可见性 | [SLSA 框架介绍](https://slsa.dev/) |

---

## 第5天：综合实战 & 面试话术打磨

| 知识点分类 | 具体知识点 | 应用场景 | 解决的问题 | 学习资源 |
|-----------|-----------|---------|-----------|---------|
| 综合实战 | Kubernetes Goat 场景演练 | 模拟真实攻防环境 | 将前四天知识落地 | [Kubernetes Goat GitHub](https://github.com/madhuakula/kubernetes-goat) |
| 云原生漏洞与代码审计 | 如何审计 Spring Boot 在 K8s 中的配置错误、环境变量泄露 | 结合自身 Java 审计经验，发现云原生应用风险 | 展示迁移能力 | [OWASP Kubernetes 安全审计清单](https://owasp.org/www-project-kubernetes-top-ten/) |
| 面试常见问题 | “你如何设计 K8s 安全基线？”、“容器逃逸的检测与响应流程” | 面试应答 | 将学习内容转化为流利话术 | 参考面试经验文章：[K8s 安全面试题](https://www.magalix.com/blog/kubernetes-security-interview-questions) |
| 总结与复盘 | 绘制自己的 K8s 安全架构图 | 面试时展示 | 巩固知识、呈现体系化理解 | 根据我们之前提供的四层架构图进行手绘练习 |

---

## 使用说明
1. **顺序学习**：建议按天顺序进行，每天完成对应知识点。  
2. **动手实验**：第2-4天尽量配合 kind 集群动手操作，加深记忆。  
3. **结合自身优势**：每学一个知识点，想一个“我过去审计的哪个漏洞/场景，可以类比到云原生”。  
4. **最后一天**：用 Kubernetes Goat 验证所学，并反复练习面试话术。

---

## 补充资源（常用工具速览）

| 工具 | 用途 | 学习链接 |
|-----|------|---------|
| Trivy | 镜像漏洞扫描 | [trivy.dev](https://trivy.dev) |
| Falco | 运行时安全监控 | [falco.org](https://falco.org) |
| OPA/Gatekeeper | 策略即代码 | [open-policy-agent.github.io](https://open-policy-agent.github.io/gatekeeper) |
| Checkov | IaC 安全扫描 | [checkov.io](https://www.checkov.io) |
| kube-bench | CIS 基线检查 | [github.com/aquasecurity/kube-bench](https://github.com/aquasecurity/kube-bench) |
| kube-hunter | 集群渗透测试 | [github.com/aquasecurity/kube-hunter](https://github.com/aquasecurity/kube-hunter) |
| Kubescape | 综合安全扫描 | [github.com/kubescape/kubescape](https://github.com/kubescape/kubescape) |

---