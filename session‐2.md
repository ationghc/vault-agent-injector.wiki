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
_Create a vault policy with read access for kv secret path test/secret/super_secret:_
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
**Check status of pod:**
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



**IGNORE INFORMATION BELOW:**

The next step is to execute kubectl describe deploy CLI on the nginx-deployment object, to understand state of deployment. 

**Step 4.**
Check output of kubectl describe deploy CLI for the fields listed below.
  
  CLI: 
  kubectl describe deploy nginx-deployment
  ```
- containers name field
- replicas field
- image field
- serviceAccount field
- conditions field
- namespace field
- annotations field
- deployment events
```

The output below from the kubectl describe deploy CLI didn't state why the pods weren't running. But, it did provide the state of the deployment.

**Output of kubectl describe deployment**
```
Name:                   nginx-deployment
Namespace:              default
Replicas:               1 desired | 1 updated | 1 total | 1 available | 0 unavailable
Pod Template:
  Annotations:      
  Service Account:  vault-auth
  Containers:
   nginx:
    
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      False   MinimumReplicasUnavailable
  Progressing    False   ProgressDeadlineExceeded
NewReplicaSet:   nginx-deployment-585f4cdbf (3/3 replicas created)
Events:          <none>
```
Since we've checked the state of the deployment, the next step is to check the state of the pods.

**Step 5.**
List only the nginx application pods. Use the -l argument to specify only the pods that have the label apps=nginx. 
  
  CLI: 
  kubectl get po -l app=nginx 

        **POD STATUS is running and the main app container has a STATUS of READY**
```
vault-agent-injector % kubectl get po -l app=nginx           
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-7b9477ddd8-vg7kc   1/1     Running   0          3s



```
  - Pod status
    - Init:0/1 means none of the initContainers have completed so far.
    - PodInitializing or Running means the Pod has already finished executing the Init Containers.

Next step determine why the pods are stuck in an initializing state.

**Step 6.**
Execute kubectl describe on an nginx application pod
```
  - Check for the name and state of each container in the pod. 
  - In the output of the kubectl describe command, there are two fields that identify the containers of a pod.
  - Init Containers
  - Container
```
**The nginx-deployment pods should have 3 containers defined in the pod spec**

**Init Container:** 
```
  - vault-agent-init: container runs until it completes its job.
    - Successfully retreives a secret from vault and store the secret in a mount point defined on a shared volume.
    - This job occurs before any other containers are started.
    - In fact, usually the other containers cannot start unless the init container completes succesfully first.
```
**Main App Container:** 
  - nginx:
    ```
    Main app container consumes the secret that the vault-agent-init initContainer stored to a mount point in the pod spec.
    ```
**SideCar Container:** 
  - vault-agent:
    ```
    container runs through out the lifecycle of the pod and continously checks for updated secrets.
    	- whereas the init container terminates after it executes and retreives the initial secret from vault successfully.  
    ```

  CLI: 
  kubectl describe po nginx-deployment-585f4cdbf-529qg

The kubectl describe po command
```
  - Describes the state of the pod and each container.
  - Notice only the vault-agent-init container is running.  
```

Below are two fields that define the pods containers from the output of the kubectl describe po command.
 ```
  - Init Containers
  - Containers
  - The containers field defines the Main app container nginx and the sideCar container vault-agent.
  - The Main app container and sideCar container depend on the initContainer vault-agent-init to complete its job successfully before they can start.
```
   
```
Init Containers:
  vault-agent-init:
    State:          Running
      Started:      Wed, 19 Jul 2023 17:31:58 -0700
    Ready:          False
```
```
Containers:
  nginx:
    State:          Waiting
      Reason:       PodInitializing
    Ready:          False
```
```
vault-agent:
    State:          Waiting
      Reason:       PodInitializing
    Ready:          False
```
The output of the describe command above didn't show the cause of the pods stuck initializing. But it did provide the state of the pod and state of its defined containers.

The next step is to check the logs of one of the application pod initContainer vault-agent-init.

**Step 7.**
Check the logs for the vault-agent-init container to understand why the other containers are stuck initializing and not running.
```
  - Usually when you run kubectl logs, it'll output the logs for the main container.
  - Since the main container didn't start, specify the running initContainer vault-agent-init by using the -c flag.
```
  CLI: 
  kubectl logs nginx-deployment-585f4cdbf-rrxdk  -c vault-agent-init

** 2 Examples of possible log errors in the application pods initContainer vault-agent-init.**

```
2023-07-21T17:00:03.034Z [INFO]  agent.auth.handler: authenticating
2023-07-21T17:00:03.037Z [ERROR] agent.auth.handler: error authenticating:
  error=
  | Error making API request.
  |
  | URL: PUT http://vault.default.svc:8200/v1/auth/kubernetes/login
  | Code: 403. Errors:
  |
  | * permission denied
   backoff=3m41.79s
```

```
2023-07-20T23:56:59.952Z [ERROR] auth.handler: error authenticating:
  error=
  | Error making API request.
  | 
  | URL: PUT http://vault.default.svc:8200/v1/auth/kubernetes/login
  | Code: 400. Errors:
  | 
  | * invalid role name "test-app"
   backoff=4m9.83s
```


**Misc Insight:**
Multiple errors can generate 403 errors, its up to you to determine where the errors are coming from. Sometimes you'll need to check the logs of the kube-system api pod for more insight on webhook issues.

CLI:
kubectl logs kube-apiserver-vault-test -n kube-system | grep injec
```
   E0720 23:17:06.739490       1 dispatcher.go:185] failed calling webhook "vault.hashicorp.com": failed to call webhook: Post "https://vault-agent-injector-svc.default.svc:443/mutate?timeout=30s": x509: certificate has expired or is not yet valid: current time 2023-07-20T23:17:06Z is after 2023-07-20T18:49:51Z
```
**If you encounter any x509 errors you can either specify the SSL details or skip-tls.**
 ```
  - To skip tls add an annotation to the deployment object nginx-deployment.
    - You have two options update the YAML file with the new annotation and re-POST it to the API or use the kubectl patch command. 
```
Update YAML Option:
```
CLI:
kubectl apply -f nginx-deployment.yaml
```
**Use k8s verb PATCH instead of updating YAML manually:**
  ```
  CLI: 
  kubectl patch deployment nginx-deployment -p '{"spec": {"template":{"metadata":{"annotations":{"vault.hashicorp.com/tls-skip-verify":"true"}}}} }'
 ```

**Quick Summary on vault-agent-injector troubleshooting steps. This should help diagnose causes of injection failure of initContainer and sideCar container into an application pod via kubernetes annotations.**
- Ensure the vault auth kubernetes method works first
  `cd /run/secrets/kubernetes.io/serviceaccount ; vault write auth/kubernetes/login jwt=@token role=test`
- Ensure that the kubernetes_host is reachable from the application pod
- Ensure that the vault-agent-injector service address is reachable from the application pod on port 8080
- Ensure that the vault-agent-injector endpoints are reachable on port 8080
- Ensure the kubernetes role has the correct serviceAccount and namespace
- Ensure application pod has the serviceAccount and is in the namespace defined in the kubernetes auth role
- Ensure there are no issues accessing the tokenreview API
- Inspect application pod mounted token, you can use a 3rd party site called jwt.io
- If a customer has aggregated logging like splunk, have them check their logs for
 	- kubernetes auth accessor id
   	- ServiceAccount
    	- The strings: unauthorized, x509, vault.hashicorp.com, "permission denied", mutate, injector


Misc:
**Command to select names of containers in pods**

CLI: 
kubectl get po nginx-deployment-585f4cdbf-fttp8 -o json | jq '.spec.containers[].name'
kubectl get po nginx-deployment-585f4cdbf-fttp8 -o json | jq '.spec.initContainers[].name'


**Logs aren't telling the full story:**
Sometimes the vault-agent-injector and the kubernetes-api log_levels are set to INFO and as a result they do not provide adequate information.
The next step would be to increase log verbosity on API server and vault-agent-injector. 

**Change vault-agent-injector log_level:**
 - Edit the deployment vault-agent-injector and change env $AGENT_INJECT_LOG_LEVEL from INFO to DEBUG
   - CLI kubectl edit deployment vault-agent-injector 

**Change Kubernetes API log_level:**
- Create SA clusterrolebinding for clusterrole edit-debug-flags-v
- Create SA default a TOKEN CLI: kubectl create token default
- Update log_level with curl CLI: curl -k -X PUT -d '4' https://127.0.0.1:50119/debug/flags/v --header "Authorization: Bearer 

**Vault will throw 403 errors for:**
* serviceAccount doesn't have system:auth-delegator clusterrolebinding
* Tokens policies doesn't have correct capabilities
* Vault server can't reach Kubernetes API
* Vault Eventual Consistency issue
