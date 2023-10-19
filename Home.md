I've installed from https://clusterctrl.com/


64-bit for Pi 3/3+/4/400/CM3/CM4/Zero2 models:

* [CNAT - Lite Controller](https://dist.8086.net/clusterctrl/bullseye/2023-05-03/2023-05-03-4-bullseye-ClusterCTRL-arm64-lite-CNAT.zip) - Lite Bullseye image for the controller (3/3+/4/400).

* [P1](https://dist.8086.net/clusterctrl/bullseye/2023-05-03/2023-05-03-4-bullseye-ClusterCTRL-arm64-lite-p1.zip) - Lite Bullseye image (Zero 2/A3+/CM3/CM4 only) P1.

* [P2](https://dist.8086.net/clusterctrl/bullseye/2023-05-03/2023-05-03-4-bullseye-ClusterCTRL-arm64-lite-p2.zip) - Lite Bullseye image (Zero 2/A3+/CM3/CM4 only) P2.

* [P3](https://dist.8086.net/clusterctrl/bullseye/2023-05-03/2023-05-03-4-bullseye-ClusterCTRL-arm64-lite-p3.zip) - Lite Bullseye image (Zero 2/A3+/CM3/CM4 only) P3.

* [P4](https://dist.8086.net/clusterctrl/bullseye/2023-05-03/2023-05-03-4-bullseye-ClusterCTRL-arm64-lite-p4.zip) - Lite Bullseye image (Zero 2/A3+/CM3/CM4 only) P4.


`sudo nano /boot/cmdline.txt`
add
`cgroup_enable=memory cgroup_memory=1`

`sudo reboot`

`sudo snap install microk8s --classic --channel=1.17/stable`