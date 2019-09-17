### 背景：
目前k8s提供了基于node的cpu、memory资源去分配和调度pod。<br>
但是业务场景中有考虑网卡和磁盘等资源情况，譬如一个服务实例使用网卡40MB/s，在一台千兆100MB/s网卡的机器上，不能让其部署3个这样的服务实例。这该怎么办呢？

### 方案：
可以使用k8s的不透明整型资源的功能。
1. 为集群中每个node添加‘mynet’资源
```
curl --header "Content-Type: application/json-patch+json" \
--request PATCH \
--data '[{"op": "add", "path": "/status/capacity/pod.alpha.kubernetes.io~1opaque-int-resource-mynet", "value": "100"}]' \
http://k8s-master:8080/api/v1/nodes/k8s-node-1/status
```
2.  创建pod, 添加该资源限制。例如test0-nginx.yaml文件：
```
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    run: nginx-test-net-0
  name: nginx-test-net-0
  namespace: default
spec:
  progressDeadlineSeconds: 10
  replicas: 3
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      run: nginx-test-net-0
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        run: nginx-test-net-0
    spec:
      containers:
      - image: nginx
        imagePullPolicy: Always
        name: nginx-test-net-0
        resources:
          limits:
            cpu: 150m
            memory: 50Mi
            pod.alpha.kubernetes.io/opaque-int-resource-mynet: 40
          requests:
            cpu: 150m
            memory: 50Mi
            pod.alpha.kubernetes.io/opaque-int-resource-mynet: 40
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: Default
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
```
3. kubectl apply -f test0-nginx.yaml 这样创建的pod，在调度时就会消耗掉net资源，就不怕网卡资源被过度占用（前提服务pod使用的网卡资源需要提前评估好），导致服务异常了。
### 参考链接：
https://kubernetes.io/zh/docs/concepts/configuration/manage-compute-resources-container/
