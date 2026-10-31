Install Kyverno:

kubectl create -f https://github.com/kyverno/kyverno/releases/download/v1.12.5/install.yaml

Wait for the Kyverno pods to become ready (this usually takes 30–60 seconds):

kubectl get pods -n kyverno --watch

Step 3: The Exercise Scenario
You will create three different policies covering Kyverno's core capabilities:

Validate Policy: Block any Pod from being created if it does not have a owner label.

Mutate Policy: Automatically inject a missing label (environment: production) into any deployment created in the prod namespace.

Generate Policy: Automatically create a default ConfigMap whenever a new namespace is created.

Step 4: Write & Apply the Policies
1. Validate Policy (Enforce Ownership Labels)

Save this manifest as validate-owner-label.yaml:

apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-owner-label
spec:
  validationFailureAction: Enforce # Blocks the request if violated
  rules:
  - name: check-for-owner-label
    match:
      any:
      - resources:
          kinds:
          - Pod
          namespaces:
          - default
    validate:
      message: "Pods in the default namespace must have an 'owner' label."
      pattern:
        metadata:
          labels:
            owner: "?*"

kubectl apply -f validate-owner-label.yaml


Test the Validate Policy:
Try creating a pod without the owner label:

kubectl run test-pod --image=nicolaka/netshoot --command -- sleep infinity

☁  Kyverno [main] ⚡  kubectl run test-pod --image=nicolaka/netshoot --command -- sleep infinity
Error from server: admission webhook "validate.kyverno.svc-fail" denied the request: 

resource Pod/default/test-pod was blocked due to the following policies 

require-owner-label:
  check-for-owner-label: 'validation error: Pods in the default namespace must have
    an ''owner'' label. rule check-for-owner-label failed at path /metadata/labels/owner/'
☁  Kyverno [main] ⚡  




Now try creating a pod with the owner label:


kubectl run test-pod --image=nicolaka/netshoot --labels="owner=platform-team" --command -- sleep infinity
pod/test-pod created
☁  Kyverno [main] ⚡  kubectl delete pod test-pod
pod "test-pod" deleted



2. Mutate Policy (Auto-Inject Environment Labels)
Save this manifest as mutate-env-label.yaml:


kubectl create namespace prod


kubectl create deployment nginx-prod --image=nginx -n prod

kubectl get deployment nginx-prod -n prod -o jsonpath='{.metadata.labels}'



3. Generate Policy (Auto-Create ConfigMap on Namespace Creation)


generate-configmap.yaml

apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-team-configmap
spec:
  rules:
  - name: generate-cm
    match:
      any:
      - resources:
          kinds:
          - Namespace
    generate:
      apiVersion: v1
      kind: ConfigMap
      name: team-config
      namespace: "{{request.object.metadata.name}}"
      synchronize: true
      data:
        data:
          notification-channel: "#devops-alerts"



kubectl create namespace engineering

kubectl get configmap team-config -n engineering -o yaml

kind delete cluster --name kyverno-lab
