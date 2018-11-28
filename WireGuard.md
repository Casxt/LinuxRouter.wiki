# 创建route
```sh
ip link add route type wireguard
wg setconf route route.conf
ip address add 10.0.0.1/24 dev route
ip link set mtu 1420 dev route
ip link set route up
ip route add 216.58.220.206/32 dev route
ip route add 180.97.158.164/32 dev route
wg set route fwmark 100
ip -4 route add 0.0.0.0/0 dev route table 100
ip -4 rule add fwmark 100 table 100
```