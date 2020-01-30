### Creating the HAProxy Server (Ubuntu 16)

### Installing

apt update

apt install -y haproxy

To enable on startup, 

systemctl enable haproxy

### Configuration

HAProxy operates almost exclusively off a single configuration file, here is the one I used. 

nano /etc/haproxy/haproxy.cfg

