This is session #2 of learning Kubernetes, while debugging vault-agent-injector.

Step 9.

**Check K8s auth config and auth role:**
```
Open a shell into the pod:
kubectl exec -it vault-0 /bin/sh
```
**Print K8s auth method configuration:**
```
vault read auth/kubernetes/config
Key                       Value
---                       -----
disable_iss_validation    true
disable_local_ca_jwt      false
issuer                    n/a
kubernetes_ca_cert        -----BEGIN CERTIFICATE----- REDACTED -----END CERTIFICATE-----                           
kubernetes_host           https://10.96.0.1:443
pem_keys                  []
```
**List K8s auth roles:**
```
vault list auth/kubernetes/role
Keys
----
devweb-app
```
_Output from list command doesn't include test-app role._

Step 10.

**Create Vault Kubernetes Auth role test-app:**
```
vault write auth/kubernetes/role/test-app bound_service_account_names=vault-auth bound_service_account_namespaces=default token_policies=test-app
```
_Restricts access by serviceAccount, namespace and assigns a policy for vault generated tokens_

Step 11.
   
**Check initContainer logs:**
```
kubectl logs nginx-deployment-585f4cdbf-rrxdk  -c vault-agent-init
2023-08-01T00:28:33.343Z [WARN] (view) vault.read(test/secret/super_secret): no secret exists at test/secret/super_secret (retry attempt 10 after "1m0s")
```
Step 12.

**Enable kv secrets engine and create a secret at path test/secret/super_secret**
```
vault secrets enable -path=test kv

vault kv put test/secret/super_secret password=p@ssword
```
Step 13.

**Confirm you can retrieve secret:**
```
vault kv get test/secret/super_secret
```
Step 14.

**Re-check initContainer logs:**
```
kubectl logs nginx-deployment-585f4cdbf-tgx75 -c vault-agent-init

2023-08-01T00:34:43.409Z [WARN] (view) vault.read(test/secret/super_secret): vault.read(test/secret/super_secret): Error making API request.

URL: GET http://vault.default.svc:8200/v1/test/secret/super_secret
Code: 403. Errors:

* 1 error occurred:
	* permission denied
```
**Create a vault policy with read access for kv secret path test/secret/super_secret:**

Step 15.
```
vault policy write test-app - <<EOF
path "test/secret/super_secret" {
capabilities = ["read"]
}
EOF
```
Step 16.

**Read vault policy test-app:**
```
vault policy read test-app
```
_Output shows read access for test/secret/super_secret._
```
path "test/secret/super_secret" {
capabilities = ["read"]
}
```
Step 17.

**Initiate the initContainer to re-auth to vault, by scaling the pod down and up:**
```
* Scale the deployment down to 0 
* Scale the deployment back up to 1 replica
* Recheck the pod container status.

kubectl scale deploy nginx-deployment --replicas=0

kubectl scale deploy nginx-deployment --replicas=1
```
**Check pod status:**
```
kubectl get po -l app=nginx
```
_Output shows there are 2 of 2 containers running._
```
NAME                               READY   STATUS    RESTARTS   AGE
nginx-deployment-68f94459b-6fx4z   2/2     Running   0          114m
```
Step 18.

**Check initContainer status:**
```
kubectl get po nginx-deployment-585f4cdbf-wjt7g -o json | jq '.status.initContainerStatuses'

"containerID": "docker://18c25eac4d55aa374419f18b8b38442ebcf617ad73fb4f9521fea414e539a4a2",
    "image": "hashicorp/vault:1.12.0",
    "imageID": "docker-pullable://hashicorp/vault@sha256:0723b1e86ef211de2f63aba10bc540956a771a6ae202f776c92bb7dfd32e6267",
    "lastState": {},
    "name": "vault-agent-init",
    "ready": true,
    "restartCount": 0,
    "state": {
      "terminated": {
        "containerID": "docker://18c25eac4d55aa374419f18b8b38442ebcf617ad73fb4f9521fea414e539a4a2",
        "exitCode": 0,
        "finishedAt": "2023-08-01T16:46:57Z",
        "reason": "Completed",
        "startedAt": "2023-08-01T16:46:56Z"
```
**Check sideCar and main app container status:**
```
kubectl get po nginx-deployment-585f4cdbf-wjt7g -o json | jq '.status.containerStatuses'

containerID": "docker://272f29527ed89aa26fbc74e9508490eddff0c9dbe096e3dcd83425747bbd0fd4",
    "image": "nginx:1.14.2",
    "imageID": "docker-pullable://nginx@sha256:f7988fb6c02e0ce69257d9bd9cf37ae20a60f1df7563c3a2a6abe24160306b8d",
    "lastState": {},
    "name": "nginx",
    "ready": true,
    "restartCount": 0,
    "started": true,
    "state": {
      "running": {
        "startedAt": "2023-08-01T16:46:57Z"
   -------------------------------------------
    "containerID": "docker://4b7dec247ad0ad190381805fcb857c3119b5dbd54fb7e3067254a616c9a721a5",
    "image": "hashicorp/vault:1.12.0",
    "imageID": "docker-pullable://hashicorp/vault@sha256:0723b1e86ef211de2f63aba10bc540956a771a6ae202f776c92bb7dfd32e6267",
    "lastState": {},
    "name": "vault-agent",
    "ready": true,
    "restartCount": 0,
    "started": true,
    "state": {
      "running": {
        "startedAt": "2023-08-01T16:46:57Z"

```
**Re-Check logs of initContainer:**
```
kubectl logs nginx-deployment-585f4cdbf-4bxwk -c vault-agent-init
```
```
2023-08-01T16:46:56.895Z [INFO]  sink.file: creating file sink
2023-08-01T16:46:56.895Z [INFO]  sink.file: file sink configured: path=/home/vault/.vault-token mode=-rw-r-----
2023-08-01T16:46:56.895Z [INFO]  template.server: starting template server
2023-08-01T16:46:56.895Z [INFO] (runner) creating new runner (dry: false, once: false)
2023-08-01T16:46:56.895Z [INFO]  sink.server: starting sink server
2023-08-01T16:46:56.896Z [INFO]  auth.handler: starting auth handler
2023-08-01T16:46:56.896Z [INFO]  auth.handler: authenticating
2023-08-01T16:46:56.896Z [INFO] (runner) creating watcher
2023-08-01T16:46:56.923Z [INFO]  auth.handler: authentication successful, sending token to sinks
2023-08-01T16:46:56.924Z [INFO]  auth.handler: starting renewal process
2023-08-01T16:46:56.924Z [INFO]  template.server: template server received new token
2023-08-01T16:46:56.924Z [INFO] (runner) stopping
2023-08-01T16:46:56.924Z [INFO] (runner) creating new runner (dry: false, once: false)
2023-08-01T16:46:56.924Z [INFO]  sink.file: token written: path=/home/vault/.vault-token
2023-08-01T16:46:56.924Z [INFO] (runner) creating watcher
2023-08-01T16:46:56.924Z [INFO] (runner) starting
2023-08-01T16:46:56.924Z [INFO]  sink.server: sink server stopped
2023-08-01T16:46:56.924Z [INFO]  sinks finished, exiting
2023-08-01T16:46:56.930Z [INFO]  auth.handler: renewed auth token
2023-08-01T16:46:57.027Z [INFO] (runner) rendered "(dynamic)" => "/vault/secrets/password.txt"
2023-08-01T16:46:57.027Z [INFO] (runner) stopping
2023-08-01T16:46:57.027Z [INFO]  template.server: template server stopped
2023-08-01T16:46:57.027Z [INFO] (runner) received finish
2023-08-01T16:46:57.027Z [INFO]  auth.handler: shutdown triggered, stopping lifetime watcher
2023-08-01T16:46:57.027Z [INFO]  auth.handler: auth handler stopped
```
**Vault-agent-init:**
```
* initContainer created sink file at configured location path=/home/vault/.vault-token
* initContainer successfully authenticated vault K8s auth method
* initContainer successfully retrieved a token from vault 
* initContainer wrote a token to the sink location
* initContainer retrieved and rendered a secret to /vault/secrets/password.txt
* initContainer terminated after completing its job
```
**Nginx:**
```
* Main app container nginx state transitioned from pending to running
* Main app is now able to retrieve a token from the mount path /vault/secrets
```
**Vault-agent**
```
* sideCar container vault-agent transitioned from pending to running
* sideCar container is periodically renewing tokens
* sideCar container is periodically checking for updated secrets
```