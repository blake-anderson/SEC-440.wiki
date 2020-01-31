### Creating the HAProxy Server (Ubuntu 16)

### Installing

apt update

apt install -y haproxy

To enable on startup, 

systemctl enable haproxy

### Configuration

HAProxy operates almost exclusively off a single configuration file, here is the one I used. 

nano /etc/haproxy/haproxy.cfg

The config file is as follows-

Global
        log /dev/log    local0
        log /dev/log    local1 notice
        chroot /var/lib/haproxy
        stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
        stats timeout 30s
        user haproxy
        group haproxy
        daemon

        # Default SSL material locations
        ca-base /etc/ssl/certs
        crt-base /etc/ssl/private

        # Default ciphers to use on SSL-enabled listening sockets.
        # For more information, see ciphers(1SSL). This list is from:
        #  https://hynek.me/articles/hardening-your-web-servers-ssl-ciphers/
        # An alternative list with additional directives can be obtained from
        #  https://mozilla.github.io/server-side-tls/ssl-config-generator/?server=haproxy
        ssl-default-bind-ciphers ECDH+AESGCM:DH+AESGCM:ECDH+AES256:DH+AES256:ECDH+AES128:DH+AES:RSA+AESGCM:RSA+AES:!aNULL:!MD5:!DSS
        ssl-default-bind-options no-sslv3

defaults
        log     global
        mode    http
        option  httplog
        option  dontlognull
        timeout connect 5000
        timeout client  50000
        timeout server  50000
        errorfile 400 /etc/haproxy/errors/400.http
        errorfile 403 /etc/haproxy/errors/403.http
        errorfile 408 /etc/haproxy/errors/408.http
        errorfile 500 /etc/haproxy/errors/500.http
        errorfile 502 /etc/haproxy/errors/502.http
        errorfile 503 /etc/haproxy/errors/503.http
        errorfile 504 /etc/haproxy/errors/504.http

frontend stats
        bind *:8404
        stats enable
        stats uri /stats
        stats refresh 10s
        stats admin if TRUE

frontend proxysite
        bind *:80
        default_backend webservers-blake

backend webservers-blake
        balance roundrobin
        server web01-blake 10.0.5.100:80 check
        server web02-blake 10.0.5.101:80 check


Finish off with

systemctl restart haproxy


This is all that needs to be done for HAProxy, navigate to http://IPADDRESSHERE/stats:8404 to see a cool stats page. 


### Setting Up Keepalived for HA, HAProxy

Install keepalived

apt get install keepalived



This also runs off of a very specific config file, much like HAProxy



nano /etc/keepalived/keepalived.conf

! Keepalived HAPROXY HA instance

  vrrp_instance VI_1 {
      state MASTER
      interface ens160
      virtual_router_id 100
      priority 100
      advert_int 1
      virtual_ipaddress {
          10.0.6.6
      }
  }


Note on the configuration- The only line that needs to be changed is the priority line, which MUST have different values for each node (Higher = Master). 

systemctl restart keepalived

To figure out master status, 

systemctl status keepalived will list out the most recent events.

