For testing purposes (router):
- need to put my VM into bridge mode to 
	- have the VM connect to the router created network 
	- think `nmap` scans
	- `nc` reverse shell
	- `file exchange` from/to router/VM (tftp, etc)
- the router creates the network (layer 3) and the bridged VM becomes a peer on that LAN
# Bridge the host's Ethernet interface
`ip a` to list network interfaces
Ethernet interface: `eno1`
## Side note: predictable network interface names
- `enoX` — **embedded** NICs (on the motherboard)
- `ensX` — NICs **on a hotplug slot** (e.g. PCI Express)
- `enpXsY` — based on **PCI bus location**
- `wlX` — wireless devices (e.g., `wlp3s0`)
## Set up bridge on your host
`ip a` to list network interfaces
Ethernet interface: `eno1`    

```zsh
# Delete any existing bridge (optional, if starting fresh)
sudo nmcli connection delete br0

# Add a new bridge
sudo nmcli connection add type bridge ifname br0 con-name br0 

# Add your physical NIC as a slave (isn't there a better word??) to the bridge
sudo nmcli connection add type ethernet con-name bridge-slave ifname eno1 master br0

# look up connection name
`nmcli connection show --active`

# bring existing connection down
nmcli connection down <connection name>

# bring up new bridge:
sudo nmcli connection up br0
```
At this point, I’ll **lose internet**, cause home router not connected to the bridge anymore (just temporarily).
After this step, the system has a bridge (`br0`) that will allow the VM to access the local network via my physical Ethernet interface `eno1`.
check the bridge, `run ip a show br0`  (on host)
 if not, check `brctl show` and if there's no interface, google again ;)
 but it worked 
#### configure VM to use the bridge
- go to `NIC` on VM
```
network source: to bridge
bridge device: select br0
device model: set to virtio
apply
```
> This means the VM will now talk through `br0` → `eno1`.
#### Final setup
- *now plug in ethernet cable to test router*  (brings bridge `br0` fully up and operational)
	- the host will now attempt to get a new IP address via DHCP from the test router, through `br0`.
- *power on test router* (wait for it to fully boot)
- start up VM, it should automatically connect to test router via bridged network (Now that `br0` is up and the router is handing out IPs, the VM’s NIC (bridged to `br0`) will correctly request and receive a **192.168.0.x** address from the test router’s DHCP server)
- check IP with `ip a`: VM now on router's network 👊
# Changing back to home lan
Once done with bridged-mode and to get back to home LAN:
- power off VM
- bring down bridge
```
sudo nmcli connection down br0
sudo nmcli connection down bridge-slave
```
- plug ethernet back into home router
- re-enable original standalone connection
	- if you didn't delete it earlier: `sudo nmcli connection up netplan-eno1`
	- if you did delete it earlier: 
```
sudo nmcli connection add type ethernet con-name home-lan ifname eno1
sudo nmcli connection up home-lan
```
- on VM, change NIC settings to `NAT`