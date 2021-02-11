# 🌀 Proton
Proton is a gateway which houses all daystram's applications at daystram.com. It runs a Kubernetes cluster (the gateway runs the master node), allowing the addition of other worker nodes hosted on other premises to increase computing capacity while also keeping the VPS cost low. K3s distribution is selected for its lightweight resource requirements.

Proton also acts as a WireGuard VPN server, as the worker nodes will attach to the cluster via this virtual network. This allows the worker nodes to lie behind a NAT'd network (e.g. homelabs or home servers) and lose the requirement to have a public IP or to expose any ports.
