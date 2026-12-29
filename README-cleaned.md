# kubernetes-tutorial
Kubernetes learning and practical tutorials
<div align="center">

# ☸️ Learn Kubernetes by Actually Building It

### A hands-on learning guide that takes you from "why do we even need Kubernetes?" to running real apps on a cluster.

**[▶ Watch the course](#-the-course)** &nbsp;·&nbsp; **[🚀 Start in 2 steps](#-start-in-2-steps)** &nbsp;·&nbsp; **[✅ Test yourself](#-can-you-answer-these)**

</div>

---

## 👋 Why this course?

Many Kubernetes tutorials show you commands. This one shows you **why** they work and **what to do when they don't**.

- 🧠 **Simple explanation first:** every concept starts with a real-world analogy before any YAML.
- ⌨️ **You write the YAML:** you build each manifest from scratch instead of copying a finished one.
- 💥 **Break things on purpose:** you see real failures and troubleshoot them the way DevOps engineers do on the job.
- 📂 **Notes for every lesson:** each module has its own guide and the exact manifests from each lesson, ready for revision.
- 📖 **Official docs included:** each guide links to the `kubernetes.io` pages for that topic, so you can go deeper.
- 💸 **Completely free:** there's no sign-up and no paywall.

## 🎯 Who it's for

| If you are... | You'll get... |
| :-- | :-- |
| 🌱 **New to Kubernetes** | A clear path through the topics, in the right order |
| 🐳 **Comfortable with Docker** | The next step: running containers at scale |
| 👩‍💻 **A developer** | The confidence to deploy your own apps |
| 🎓 **Preparing for interviews, the CKA or the CKAD** | Hands-on practice and notes you can revise from |

**You'll need** basic Docker knowledge and some comfort with the Linux command line. 

---

## 🗺️ Your learning path

**🧱 Setup and basics → 🏷️ Organizing → ⚙️ Workloads → 🌐 Networking → 💾 Storage → 🔧 Configuration and reliability → 📈 Autoscaling → 🔐 Security and scheduling → 🚀 Helm and CRDs**

By the end, you'll be able to:

- ✅ Set up a cluster with KIND, Minikube or Kubeadm
- ✅ Deploy, update and roll back applications without downtime
- ✅ Expose apps with Services, Ingress and the Gateway API
- ✅ Keep data safe with persistent storage
- ✅ Manage configuration and secrets properly
- ✅ Keep apps healthy and scale them automatically
- ✅ Lock down access with RBAC and NetworkPolicies
- ✅ Package apps with Helm and extend Kubernetes with CRDs

---

## 🚀 Start in 2 steps

**1. Get the code.** Clone your repository:

```bash
git clone https://github.com/vikramaditya2080/kubernetes-tutorial.git
cd kubernetes-tutorial
```

**2. Build your first cluster.** Open **[Module 1](./1-install-kubernetes)**, pick an install option and follow the installation guide.

> 💡 **Get the most from it:** follow the topics in order and keep your terminal open, and type the manifests yourself. Typing them is how the syntax sticks.

---

## 📚 The course

> ✅ **Track your progress:** the lists below are checklists. In your fork, change `[ ]` to `[x]` in this file as you finish each module.

### 🧭 Start here

### 🧱 Setup and core basics

- [ ] **1.** [Install a cluster: KIND, Minikube and Kubeadm](./1-install-kubernetes)
- [ ] **2.** [Key Kubernetes terminology](./2-kubernetes-terminologies)
- [ ] **3.** [Essential kubectl commands](./3-kubectl-kubernetes)
- [ ] **4.** [Pods: multi-container, sidecar and pause containers](./4-pods-kubernetes)
- [ ] **5.** [Writing Kubernetes YAML manifests](./5-yaml-for-kubernetes)

### 🏷️ Organizing resources

- [ ] **6.** [Namespaces](./6-namespaces-in-kubernetes)
- [ ] **7.** [Labels and selectors](./7-labels-and-selectors)

### ⚙️ Workloads

- [ ] **8.** [Deployments](./8-deployments-in-kubernetes)
- [ ] **9.** [ReplicaSet vs Deployment and self-healing](./9-replicaset-vs-deployment)
- [ ] **10.** [Rolling updates and rollbacks](./10-rolling-updates-and-rollback)
- [ ] **11.** [DaemonSets](./11-daemonsets-kubernetes)
- [ ] **12.** [Jobs and CronJobs](./12-jobs-and-cronjobs-kubernetes)
- [ ] **13.** [StatefulSets, headless Services and a MySQL demo](./13-statefulsets-in-kubernetes)

### 🌐 Networking

- [ ] **14.** [Networking basics: Pod IP, ClusterIP and Services](./14-networking-in-kubernetes)
- [ ] **15.** [Services: port vs targetPort, Endpoints and DNS](./15-services-in-kubernetes)
- [ ] **16.** [ClusterIP vs NodePort vs LoadBalancer](./16-clusterip-nodeport-loadbalancer)
- [ ] **17.** [Ingress with the NGINX Ingress Controller](./17-ingress-in-kubernetes)
- [ ] **18.** [Pod-to-Pod networking and CNI](./18-kubernetes-resource-networking)
- [ ] **19.** [Gateway API: from Ingress annotations to HTTPRoute](./19-gateway-api-kubernetes)

### 💾 Storage

- [ ] **20.** [Volumes: emptyDir and hostPath](./20-volumes-in-kubenetes)
- [ ] **21.** [PersistentVolumes: lifecycle and reclaim policy](./21-persistent-volumes-kubernetes)
- [ ] **22.** [PersistentVolumeClaims](./22-pvc-in-kubernetes)
- [ ] **23.** [StorageClass and dynamic provisioning](./23-storageclass-in-kuberbetes)

### 🔧 Configuration and reliability

- [ ] **24.** [ConfigMaps](./24-configmaps-kubernetes)
- [ ] **25.** [Secrets](./25-secrets-in-kubernetes)
- [ ] **26.** [Probes: liveness, readiness and startup](./26-probes-in-kubernetes)
- [ ] **27.** [Requests and limits: QoS and OOMKilled](./27-requests-limits-kubernetes)

### 📈 Autoscaling

- [ ] **28.** [Horizontal Pod Autoscaler (HPA)](./28-hpa-in-kubernetes)
- [ ] **29.** [Vertical Pod Autoscaler (VPA)](./29-vpa-in-kubernetes)

### 🔐 Security and scheduling

- [ ] **30.** [RBAC: Role, RoleBinding, ClusterRole and ClusterRoleBinding](./30-RBAC-in-kubernetes)
- [ ] **31.** [Service accounts and tokens](./31-service-accounts-in-kubernetes)
- [ ] **32.** [Taints and tolerations](./32-taints-and-tolerations-in-kubernetes)
- [ ] **33.** [Node affinity](./33-node-affinity-kubernetes)
- [ ] **34.** [Network policies: Ingress vs Egress with Calico](./34-network-policies-in-kubernetes)

### 🚀 Extending Kubernetes

- [ ] **35.** [Helm: create your first chart](./35-helm-in-kubernetes)
- [ ] **36.** [Custom Resource Definitions (CRDs)](./36-crd-in-kubernetes)

---

## ✅ Can you answer these?

Try these before and after the course. Each answer is in the module linked next to it.

1. Why isn't a Pod's IP address enough for other apps to rely on? ([Module 15](./15-services-in-kubernetes))
2. What's the difference between `port`, `targetPort` and `nodePort`? ([Module 16](./16-clusterip-nodeport-loadbalancer))
3. Why would you use a Deployment rather than a bare ReplicaSet? ([Module 9](./9-replicaset-vs-deployment))
4. What's the difference between a readiness probe and a liveness probe? ([Module 26](./26-probes-in-kubernetes))
5. What does it mean when a container is `OOMKilled`? ([Module 27](./27-requests-limits-kubernetes))
6. What does a Service do when a Pod behind it is replaced? ([Module 15](./15-services-in-kubernetes))
7. Is a Kubernetes Secret encrypted by default? ([Module 25](./25-secrets-in-kubernetes))
8. Why would you choose a StatefulSet for a database? ([Module 13](./13-statefulsets-in-kubernetes))

---

## 📖 Official documentation

- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [Kubernetes basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Concepts](https://kubernetes.io/docs/concepts/)
- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

---

<div align="center">

</div>
(all K8S files added)
