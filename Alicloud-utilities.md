Alibaba compute resources are managed by the Resource Orchestration Services (ROS) and ossutil commands. Please see [Alicloud setup](Alicloud-setup) for installation instructions.

## Starting a k8s cluster

The Matlab commands to start up a cluster on the Alicloud are

```
% Create a Kubernetes cluster using a template. 
alicloud = acloud;
MasterType = 'ecs.n1.medium';
WorkerType = MasterType;
[result, status, masterIp, cmd] = alicloud.k8sCreate('ros-demo',MasterType,WorkerType,'2');

% copy kube config file from alicloud master machine to local machine.
cmd = sprintf('scp root@%s:/etc/kubernetes/kube.conf $HOME/.kube/config',masterIp);
system(cmd);
```

## Running a docker image (PBRT-V2-Spectral)
