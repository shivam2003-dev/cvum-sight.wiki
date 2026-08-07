````md
# CKA Mock Exam – Short Cheat Sheet

## Setup

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
````

Generate YAML:

```bash
k run <pod> --image=<image> $do > pod.yaml
k create deployment <name> --image=<image> $do > deploy.yaml
```

---

## Namespace / NotFound

If resource says `NotFound`, check namespace first:

```bash
k get po -A | grep <name>
k get deploy -A | grep <name>
k get svc -A | grep <name>
```

---

## Deployment

```bash
k create deployment <name> --image=<image> --replicas=<n>
```

```bash
k scale deploy <name> --replicas=<n>
```

---

## Service

ClusterIP:

```bash
k expose pod <pod> --name=<svc> --port=<port>
```

NodePort:

```bash
k expose deploy <deploy> \
  --name=<svc> \
  --type=NodePort \
  --port=<svc-port> \
  --target-port=<pod-port>
```

Exact NodePort:

```bash
k edit svc <svc>
```

```yaml
ports:
- port: 8080
  targetPort: 8080
  nodePort: 30082
```

Remember:

```text
NodePort → Service port → targetPort
```

---

## Troubleshooting Pod

Always follow:

```text
GET → DESCRIBE → LOGS → FIX → VERIFY
```

```bash
k get po
k describe po <pod>
k logs <pod>
```

Multi-container:

```bash
k logs <pod> -c <container>
```

If `PodInitializing`, check init container:

```bash
k get po <pod> -o jsonpath='{.spec.initContainers[*].name}'
k logs <pod> -c <init-container>
```

Events are usually the fastest clue:

```bash
k describe po <pod>
```

---

## Multi-container Shared Volume

Temporary shared storage:

```yaml
volumeMounts:
- name: shared
  mountPath: /data

volumes:
- name: shared
  emptyDir: {}
```

`emptyDir` = non-persistent, Pod lifetime.

---

## Downward API

Node name:

```yaml
env:
- name: NODE_NAME
  valueFrom:
    fieldRef:
      fieldPath: spec.nodeName
```

---

## PersistentVolume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: <name>
spec:
  capacity:
    storage: 100Mi
  accessModes:
  - ReadWriteMany
  hostPath:
    path: /data
```

Important:

```text
accessModes ✅
accessMode  ❌
```

Modes:

```text
RWO = ReadWriteOnce
RWX = ReadWriteMany
ROX = ReadOnlyMany
```

---

## HPA Important Fields

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: <deploy>

  minReplicas: 1
  maxReplicas: 10

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50

  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

---

## VPA Important Fields

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: <deploy>

  updatePolicy:
    updateMode: Recreate
```

Check VPA CRDs:

```bash
k get crd | grep verticalpodautoscaler
```

---

## Gateway API

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: <name>
  namespace: <ns>
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    protocol: HTTP
    port: 80
```

Check:

```bash
k get gateway -A
k get gatewayclass
```

---

## Helm

```bash
helm repo update
helm list -A
helm search repo <chart>
```

Upgrade exact version:

```bash
helm upgrade <release> <repo/chart> \
  -n <namespace> \
  --version <version>
```

Verify:

```bash
helm list -n <namespace>
```

Remember:

```text
Release name != Chart name
```

---

## JSONPath Quick Checks

```bash
k get po <pod> -o jsonpath='{.spec.nodeName}{"\n"}'
```

```bash
k get svc <svc> -o jsonpath='{.spec.ports[0].nodePort}{"\n"}'
```

```bash
k get deploy <deploy> -o jsonpath='{.spec.replicas}{"\n"}'
```

---

## `kubectl explain`

If you forget YAML structure:

```bash
k explain pv.spec
k explain pod.spec.containers
k explain deployment.spec
```

Recursive:

```bash
k explain <resource>.spec --recursive
```

---

## CKA Golden Rules

```text
1. Use imperative commands whenever possible.
2. Generate YAML instead of writing everything manually.
3. NotFound → check namespace.
4. Broken Pod → describe + Events + logs.
5. PodInitializing → inspect initContainers.
6. Service not working → check selectors/endpoints.
7. YAML errors → indentation + exact field spelling.
8. Verify every answer after creating it.
9. Don't spend too long fighting `kubectl edit`.
10. Use `kubectl explain` when you forget syntax.
```

```
```
