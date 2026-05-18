# kubernetes-production

> Manifests, Helm values e runbooks para clusters Kubernetes em produção. Padrões aplicados em ambientes reais com foco em alta disponibilidade, segurança e operação sustentável.

---

## Casos de uso

| Cenário | Solução |
|---|---|
| Aplicação stateless com alto tráfego | Deployment + HPA + PodDisruptionBudget |
| Zero-downtime deploy | RollingUpdate com readiness/liveness probes |
| Gestão de secrets | External Secrets Operator + AWS Secrets Manager |
| Exposição de serviços | Ingress NGINX + cert-manager + TLS automático |
| Limitação de recursos por namespace | ResourceQuota + LimitRange |
| Isolamento de workloads | NetworkPolicy + RBAC |
| Backup de volumes | Velero + S3 |

---

## Estrutura

```
kubernetes-production/
├── base/
│   ├── namespace.yaml
│   ├── resource-quota.yaml
│   ├── limit-range.yaml
│   └── network-policy.yaml
├── apps/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   └── pdb.yaml
├── helm-values/
│   ├── ingress-nginx/
│   │   └── values.yaml
│   ├── cert-manager/
│   │   └── values.yaml
│   ├── external-secrets/
│   │   └── values.yaml
│   └── velero/
│       └── values.yaml
├── rbac/
│   ├── developer-role.yaml
│   ├── readonly-role.yaml
│   └── ci-serviceaccount.yaml
├── runbooks/
│   ├── node-not-ready.md
│   ├── pod-crashloopbackoff.md
│   ├── oom-killed.md
│   └── certificate-renewal.md
└── README.md
```

---

## Namespace com quotas e limites

```yaml
# base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    environment: production
    managed-by: terraform
---
# base/resource-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.cpu: "40"
    limits.memory: 80Gi
    pods: "50"
    services: "20"
    persistentvolumeclaims: "10"
---
# base/limit-range.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: production
spec:
  limits:
  - type: Container
    default:
      cpu: 500m
      memory: 512Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    max:
      cpu: "4"
      memory: 8Gi
```

---

## Deployment production-ready

```yaml
# apps/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: production
  labels:
    app: app
    version: "1.0.0"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0  # zero-downtime obrigatório
  template:
    metadata:
      labels:
        app: app
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - app
            topologyKey: kubernetes.io/hostname  # distribui pods em nodes diferentes
      containers:
      - name: app
        image: registry/app:1.0.0
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
        securityContext:
          runAsNonRoot: true
          runAsUser: 1000
          readOnlyRootFilesystem: true
          allowPrivilegeEscalation: false
        envFrom:
        - secretRef:
            name: app-secrets
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: app
```

---

## HPA e PodDisruptionBudget

```yaml
# apps/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: app
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Pods
        value: 2
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300  # evita flapping
      policies:
      - type: Pods
        value: 1
        periodSeconds: 120
---
# apps/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
  namespace: production
spec:
  minAvailable: 2  # garante mínimo durante manutenção de nodes
  selector:
    matchLabels:
      app: app
```

---

## NetworkPolicy

```yaml
# base/network-policy.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-controller
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: app
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx
```

---

## RBAC — Service Account para CI/CD

```yaml
# rbac/ci-serviceaccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ci-deployer
  namespace: production
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "update", "patch"]
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list"]
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ci-deployer
  namespace: production
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: ci-deployer
subjects:
- kind: ServiceAccount
  name: ci-deployer
  namespace: production
```

---

## Runbook: Pod em CrashLoopBackOff

```markdown
# runbooks/pod-crashloopbackoff.md

## Sintoma
Pod reiniciando em loop. STATUS: CrashLoopBackOff

## Diagnóstico rápido

# Ver logs do container atual
kubectl logs <pod-name> -n production

# Ver logs do container anterior (antes do crash)
kubectl logs <pod-name> -n production --previous

# Descrever o pod para ver eventos e exit codes
kubectl describe pod <pod-name> -n production

## Causas comuns e soluções

### Exit code 1 — erro da aplicação
Verificar logs. Geralmente misconfiguration ou variável de ambiente faltando.

### Exit code 137 — OOMKilled
Memory limit muito baixo. Aumentar limits.memory no deployment.
Verificar: kubectl top pod <pod-name> -n production

### Exit code 143 — SIGTERM não tratado
Aplicação não implementa graceful shutdown.
Adicionar preStop hook no container spec.

### Readiness probe falhando
Aplicação demora para iniciar.
Aumentar initialDelaySeconds na readinessProbe.

## Escalação
Se não resolver em 15 minutos: acionar time LastLevel via WhatsApp.
```

---

## Contato

[![Site](https://img.shields.io/badge/Site-lastlevel.com.br-00f5ff?style=flat-square)](https://lastlevel.com.br)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Fale_conosco-00e87a?style=flat-square&logo=whatsapp)](https://wa.me/554137987968)
