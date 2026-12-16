# Show That It Works

The following section documents the verification of the ClaimDesk deployment, including Docker image optimization, non-root container execution, Kubernetes pod distribution, self-healing, and PostgreSQL behavior.

---

## 1. [x] Image size before and after, and the user it runs as

**Question:** What was the size of your Docker image before and after optimization? Which user does the container run as?

**Answer / Learning:**

I inspected the Docker image size using `docker images` before and after applying the multi-stage Docker build.

I also verified the user running inside the container using:

```bash
docker run --rm claimdesk:day1 whoami
```

The multi-stage Dockerfile helped reduce the final image size by separating the build environment from the production runtime. Running the application as a non-root user improves container security by limiting unnecessary privileges.

**Evidence to record in notes.md:**

- **Image size before optimization:** 1.74 GB (`claims-app:tag1`)
- **Image size after optimization:** 252 MB (`claimdesk:day1`)
- **Container user:** `appuser`

```
$ docker images claimdesk
IMAGE            ID             DISK USAGE   CONTENT SIZE
claimdesk:day1   fc3e77af0bdf        252MB         60.6MB

$ docker run --rm claimdesk:day1 whoami
appuser
```

---

## 2. [x] Kubernetes pods before and after deleting one application pod

**Question:** What was the output of `kubectl get pods -o wide` before and after deleting one application pod? What happened, and what does the NODE column show?

**Answer / Learning:**

Initially, the cluster had two ClaimDesk application pods and one PostgreSQL pod running.

I checked their status and node distribution using:

```bash
kubectl get pods -o wide
```

I then intentionally deleted one ClaimDesk application pod:

```bash
kubectl delete pod claimdesk-85476d9b45-xjxxv --force --grace-period=0
```

Kubernetes automatically detected that the number of application pods had dropped below the desired replica count (`replicas: 2`).

The ReplicaSet controller created a replacement pod without manual intervention. The replacement pod went through the following stages:

```
Pending → ContainerCreating → Running
```

The NODE column in `kubectl get pods -o wide` helped me observe where the original and replacement pods were scheduled. Kubernetes selected an available worker node for the replacement.

**Evidence to record in notes.md:**

Output of `kubectl get pods -o wide` **before** deleting the pod:

```
NAME                         READY   STATUS    RESTARTS   AGE   IP               NODE
claimdesk-85476d9b45-7dtqg   1/1     Running   0          26m   192.168.4.189    ip-192-168-21-145.ap-southeast-2.compute.internal
claimdesk-85476d9b45-xjxxv   1/1     Running   0          25m   192.168.52.18    ip-192-168-40-153.ap-southeast-2.compute.internal
postgres-795c958c4c-k9jqs    1/1     Running   0          27m   192.168.30.134   ip-192-168-21-145.ap-southeast-2.compute.internal
```

Output **after** the replacement pod reached Running:

```
NAME                         READY   STATUS    RESTARTS   AGE   IP               NODE
claimdesk-85476d9b45-7dtqg   1/1     Running   0          30m   192.168.4.189    ip-192-168-21-145.ap-southeast-2.compute.internal
claimdesk-85476d9b45-qckn5   1/1     Running   0          75s   192.168.52.18    ip-192-168-40-153.ap-southeast-2.compute.internal
postgres-795c958c4c-k9jqs    1/1     Running   0          32m   192.168.30.134   ip-192-168-21-145.ap-southeast-2.compute.internal
```

One-sentence explanation of the self-healing behavior and node placement:

> When I deleted `claimdesk-85476d9b45-xjxxv`, the ReplicaSet saw only 1 of the 2 desired pods running and automatically created `claimdesk-85476d9b45-qckn5`, and the NODE column shows it was scheduled on `ip-192-168-40-153`, the worker node with a free slot.

---

## 3. [x] What happened to the claims when the PostgreSQL pod was deleted, and why?

**Question:** What happened to the claims when you deleted the PostgreSQL pod? Why did this happen?

**Answer / Learning:**

PostgreSQL was deployed inside the Kubernetes cluster using a Deployment with `replicas: 1`.

When I deleted the PostgreSQL pod, Kubernetes automatically created a replacement pod because the Deployment continuously maintains the desired replica count.

However, the PostgreSQL database was running inside the container without a separately configured persistent volume for data storage. Therefore, when the original PostgreSQL pod was deleted, its container-local database data was lost.

As a result, the previously seeded four insurance claims were no longer available after the replacement PostgreSQL instance started with an empty database.

This demonstrated the difference between Kubernetes self-healing and data persistence:

- Kubernetes can automatically recreate a deleted pod.
- Recreating a database pod does not automatically restore its previous data.
- Persistent storage is required to retain database data when pods are replaced.

**Evidence:**

Claims before deleting PostgreSQL:

```
$ python3 scripts/seed.py http://localhost:8080
created claim 1 Priya Nair
created claim 2 Arjun Mehta
created claim 3 Fatima Shaikh
created claim 4 Rahul Verma

$ curl http://localhost:8080/claims
[{"policy_number":"MM-POL-40112","customer_name":"Rahul Verma","claim_type":"travel","amount":"18200.00","description":"Lost baggage, Delhi to Singapore","id":4,"status":"submitted"},{"policy_number":"MM-POL-31877","customer_name":"Fatima Shaikh","claim_type":"property","amount":"76000.00","description":"Water leak from upstairs flat","id":3,"status":"submitted"},{"policy_number":"MM-POL-20981","customer_name":"Arjun Mehta","claim_type":"health","amount":"128500.00","description":"Knee surgery, planned","id":2,"status":"submitted"},{"policy_number":"MM-POL-10234","customer_name":"Priya Nair","claim_type":"motor","amount":"45000.00","description":"Rear bumper damage, parking lot","id":1,"status":"submitted"}]
```

Deleting and recreating the PostgreSQL pod:

```
$ kubectl delete pod postgres-795c958c4c-k9jqs
pod "postgres-795c958c4c-k9jqs" deleted from default namespace

$ kubectl get pods -w
NAME                         READY   STATUS              RESTARTS   AGE
claimdesk-85476d9b45-7dtqg   1/1     Running             0          34m
claimdesk-85476d9b45-qckn5   1/1     Running             0          4m48s
postgres-795c958c4c-rh2sl    0/1     ContainerCreating   0          1s
postgres-795c958c4c-rh2sl    1/1     Running             0          47s
```

Claims after PostgreSQL recreation:

```
$ curl http://localhost:8080/claims
[]
```

---

## Done When – Deployment Verification Checklist

- [x] notes.md answers all three questions, including image sizes, container user, pod distribution before and after deletion, and PostgreSQL data loss behavior.
- [x] A deleted application pod is automatically replaced without manual intervention.
- [x] GET /claims through port-forward returns the 4 sample insurance claims.
- [x] `kubectl get pods` shows 2 ClaimDesk application pods and 1 PostgreSQL pod running.
- [x] Image is pushed to the private Amazon ECR repository (`dev/claimdesk`). *(Region: ap-southeast-2, where my EKS cluster `vilas-eks` runs.)*
- [ ] Image is multi-stage, runs as a non-root user and has a health check. *(Multi-stage ✔, non-root `appuser` ✔, health check: <!-- paste output of: docker inspect --format '{{json .Config.Healthcheck}}' claimdesk:day1 -->)*

---

## Verification Commands

```bash
# 1. Check Docker image size
docker images

# 2. Check the user inside the container
docker run --rm claimdesk:day1 whoami

# 3. Check Kubernetes pods and node distribution
kubectl get pods -o wide

# 4. Delete one ClaimDesk application pod
kubectl delete pod <pod-name> --force --grace-period=0

# 5. Watch the replacement pod
kubectl get pods -o wide -w

# 6. Delete the PostgreSQL pod
kubectl delete pod <postgres-pod-name>

# 7. Watch PostgreSQL pod recreation
kubectl get pods -o wide -w

# 8. Verify claims after PostgreSQL recreation
kubectl port-forward svc/claimdesk 8080:80
curl http://localhost:8080/claims
```

> Note: The image sizes, whoami output, and actual pod outputs were copied from my terminal into notes.md. No estimated values were used as execution evidence.