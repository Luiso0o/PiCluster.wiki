There is a buy in the nodes, always telling NotReady

We edit the file:

`/var/snap/microk8s/current/args/kubelet`

and we add the line at the end:


`--eviction-hard="memory.available<500Mi,nodefs.available<1Gi,imagefs.available<1Gi"`


Then we stop an start.