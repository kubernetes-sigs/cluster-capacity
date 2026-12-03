# Cluster capacity analysis framework
[![Build Status](https://travis-ci.org/kubernetes-sigs/cluster-capacity.svg?branch=master)](https://travis-ci.org/kubernetes-sigs/cluster-capacity)

Implementation of [cluster capacity analysis](https://github.com/kubernetes-sigs/cluster-capacity/blob/master/doc/cluster-capacity.md).

## Intro

As new pods get scheduled on nodes in a cluster, more resources get consumed.
Monitoring available resources in the cluster is very important
as operators can increase the current resources in time before all of them get exhausted.
Or, carry different steps that lead to increase of available resources.

Cluster capacity consists of capacities of individual cluster nodes.
Capacity covers CPU, memory, disk space and other resources.

Overall remaining allocatable capacity is a rough estimation since it does not assume all resources being distributed among nodes.
Goal is to analyze remaining allocatable resources and estimate available capacity that is still consumable
in terms of a number of instances of a pod with given requirements that can be scheduled in a cluster.

## Build and Run

Clone the repository and build it with the Go version specified in [go.mod](go.mod):

```sh
git clone https://github.com/kubernetes-sigs/cluster-capacity
cd cluster-capacity
make build
```

With a kubeconfig for a running cluster, simulate scheduling the example pod:

```sh
./_output/bin/cluster-capacity --podspec=examples/pod.yaml
```

The tool uses your kubeconfig by default. Pass `--kubeconfig` to select
a specific file. To see the available options, run:

```sh
./_output/bin/cluster-capacity --help
```

## Demonstration

Run the simulator in verbose mode to see the pod's resource requirements
and the distribution of the simulated pods across nodes:

```sh
./_output/bin/cluster-capacity --podspec=examples/pod.yaml --verbose
```

This report is from a test node with 2 allocatable CPUs, 1 GiB of
allocatable memory, and no running workloads.

```text
small-pod pod requirements:
	- CPU: 150m
	- Memory: 100Mi

The cluster can schedule 10 instance(s) of the pod small-pod.

Termination reason: Unschedulable: 0/1 nodes are available: 1 Insufficient memory. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.

Pod distribution among nodes:
small-pod
	- quickstart-node: 10 instance(s)
```

To see how a workload affects the estimate, create the example nginx
ReplicationController in a test cluster and scale it to six replicas:

```sh
kubectl --namespace default create -f examples/rc.yml
kubectl --namespace default scale --replicas=6 -f examples/rc.yml
kubectl --namespace default wait --for=jsonpath='{.status.readyReplicas}'=6 rc/nginx --timeout=120s
```

Run the same analysis again. The resource requests of the new pods can reduce
the number of instances of the example pod that fit on the cluster.

```sh
./_output/bin/cluster-capacity --podspec=examples/pod.yaml --verbose
```

The second report accounts for all six nginx replicas on the same node.

```text
small-pod pod requirements:
	- CPU: 150m
	- Memory: 100Mi

The cluster can schedule 4 instance(s) of the pod small-pod.

Termination reason: Unschedulable: 0/1 nodes are available: 1 Insufficient memory. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.

Pod distribution among nodes:
small-pod
	- quickstart-node: 4 instance(s)
```

Remove the demonstration workload when finished:

```sh
kubectl --namespace default delete -f examples/rc.yml
```

## Output format
`cluster capacity` command has a flag `--output (-o)` to format its output as json or yaml.

```sh
$ ./_output/bin/cluster-capacity --podspec=examples/pod.yaml -o json
$ ./_output/bin/cluster-capacity --podspec=examples/pod.yaml -o yaml
```

The json or yaml output is not versioned and is not guaranteed to be stable across various releases.

## Running Cluster Capacity as a Job Inside of a Pod

This example uses a local image and the `default` namespace, which is
where [config/rbac.yaml](config/rbac.yaml) creates the service account.

### 1. Build the image and make it available to the cluster

From the repository root, build the image for your cluster's node architecture.
For example, on AMD64:

```sh
docker build --build-arg ARCH=amd64 --build-arg VERSION=local -t cluster-capacity:local .
```

The Job uses `imagePullPolicy: Never`. For a local kind cluster, load the
image into the nodes before creating the Job:

```sh
kind load docker-image cluster-capacity:local
```

Pass `--name` if you created a named kind cluster. On other clusters, make
the image available to the nodes or publish it to a registry and update the
Job's image reference and pull policy.

### 2. Create the service account and input ConfigMap

```sh
kubectl apply -f config/rbac.yaml
kubectl --namespace default create configmap cluster-capacity-configmap \
  --from-file=pod.yaml=examples/pod.yaml
```

The pod specification is the input to the simulator. The ConfigMap makes
it available to the Job as `/test-pod/pod.yaml`.

### 3. Run the Job and read the report

Save the following as `cluster-capacity-job.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: cluster-capacity-job
spec:
  template:
    spec:
      serviceAccountName: cluster-capacity-sa
      restartPolicy: Never
      containers:
        - name: cluster-capacity
          image: cluster-capacity:local
          imagePullPolicy: Never
          env:
            - name: CC_INCLUSTER
              value: "true"
          command:
            - /bin/cluster-capacity
          args:
            - --podspec=/test-pod/pod.yaml
            - --verbose
          volumeMounts:
            - name: test-volume
              mountPath: /test-pod
              readOnly: true
      volumes:
        - name: test-volume
          configMap:
            name: cluster-capacity-configmap
```

`CC_INCLUSTER` makes the tool use the Job's service account to connect to
the cluster. The image is built from `scratch`, so the Job runs the binary
directly.

```sh
kubectl --namespace default create -f cluster-capacity-job.yaml
kubectl --namespace default wait --for=condition=Complete job/cluster-capacity-job --timeout=120s
kubectl --namespace default logs job/cluster-capacity-job
```

Look for `The cluster can schedule ...` in the logs. The number of instances
depends on the workload and capacity of your cluster.

Remove the Job and ConfigMap when finished:

```sh
kubectl --namespace default delete job cluster-capacity-job
kubectl --namespace default delete configmap cluster-capacity-configmap
```

If you created the RBAC resources for this example and no other jobs use
them, remove them with `kubectl delete -f config/rbac.yaml`.

## Pod spec generator: genpod

`genpod` is an internal tool to cluster capacity, and could be used to create sample pod spec.
In general, users are recommended to provide their own pod spec file as part of analysis

As pods are part of a namespace with resource limits and additional constraints (e.g. node selector forced by namespace annotation),
it is natural to analyse how many instances of a pod with maximal resource requirements can be scheduled.
In order to generate the pod spec, you can run:

```sh
$ ./_output/bin/genpod --kubeconfig <path to kubeconfig>  --namespace <namespace>
```

Assuming at least one resource limits object is available with at least one maximum resource type per pod.
If multiple resource limits objects per namespace are available, minimum of all maximum resources per type is taken.
If a namespace is annotated with `openshift.io/node-selector`, the selector is set as pod's node selector.

**Example**:

Assuming `cluster-capacity` namespace with `openshift.io/node-selector: "region=hpc,load=high"` annotation
and resource limits are created (see `examples/namespace.yml` and `examples/limits.yml`)

```sh
$ kubectl describe limits hpclimits --namespace cluster-capacity
Name:           hpclimits
Namespace:      cluster-capacity
Type            Resource        Min     Max     Default Request Default Limit   Max Limit/Request Ratio
----            --------        ---     ---     --------------- -------------   -----------------------
Pod             cpu             10m     200m    -               -               -
Pod             memory          6Mi     100Mi   -               -               -
Container       memory          6Mi     20Mi    6Mi             6Mi             -
Container       cpu             10m     50m     10m             10m             -

```

```sh
$ ./_output/bin/genpod --kubeconfig <path to kubeconfig>  --namespace cluster-capacity
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  name: cluster-capacity-stub-container
  namespace: cluster-capacity
spec:
  containers:
  - image: gcr.io/google_containers/pause:2.0
    imagePullPolicy: Always
    name: cluster-capacity-stub-container
    resources:
      limits:
        cpu: 200m
        memory: 100Mi
      requests:
        cpu: 200m
        memory: 100Mi
  dnsPolicy: Default
  nodeSelector:
    load: high
    region: hpc
  restartPolicy: OnFailure
status: {}
```

## Roadmap

Underway:

* analysis covering scheduler and admission controller
* generic framework for any scheduler created by the default scheduler factory
* continuous stream of estimations

Would like to get soon:

* include multiple schedulers
* accept a list (sequence) of pods
* extend analysis with volume handling
* define common interface each scheduler need to implement if embedded in the framework

Other possibilities:

* incorporate re-scheduler
* incorporate preemptive scheduling
* include more of Kubelet's behaviour (e.g. recognize memory pressure, secrets/configmap existence test)

## Community, discussion, contribution, and support

Learn how to engage with the Kubernetes community on the [community page](http://kubernetes.io/community/).

You can reach the maintainers of this project at:

- [Slack channel](https://kubernetes.slack.com/messages/sig-scheduling)
- [Mailing list](https://groups.google.com/forum/#!forum/kubernetes-sig-scheduling)

### Code of conduct

Participation in the Kubernetes community is governed by the [Kubernetes Code of Conduct](code-of-conduct.md).
