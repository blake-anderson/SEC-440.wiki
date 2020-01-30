Well, the formatting looks like trash, but I'm not putting in 300000 enter's to make it look nice.
Open the file in editor, and it looks totally normal. 


interfaces {
    ethernet eth0 {
        address 10.0.17.100/24
        description WAN
        duplex auto
        hw-id 00:50:56:a1:cb:87
        smp_affinity auto
        speed auto
        vrrp {
            vrrp-group 150 {
                advertise-interval 1
                preempt true
                priority 200
                sync-group wansync-group0
                virtual-address 10.0.17.70/24
            }
        }
    }
    ethernet eth1 {
        address 10.0.5.2/24
        description LAN
        duplex auto
        hw-id 00:50:56:a1:b0:48
        smp_affinity auto
        speed auto
        vrrp {
            vrrp-group 200 {
                advertise-interval 1
                preempt true
                priority 200
                sync-group lansync-group0
                virtual-address 10.0.5.1/24
            }
        }
    }
    ethernet eth2 {
        address 10.0.6.2/24
        description DMZ
        duplex auto
        hw-id 00:50:56:a1:69:28
        smp_affinity auto
        speed auto
        vrrp {
            vrrp-group 250 {
                advertise-interval 1
                preempt true
                priority 200
                sync-group dmzsync-group0
                virtual-address 10.0.6.1/24
            }
        }
    }
    loopback lo {
    }
}
nat {
    destination {
        rule 100 {
            description "HTTP Port Forward to HAPROXY VIP"
            destination {
                port 80
            }
            inbound-interface eth0
            protocol tcp
            translation {
                address 10.0.6.6
            }
        }
        rule 110 {
            description "SSH Port Forward to Web01"
            destination {
                port 22
            }
            inbound-interface eth0
            protocol tcp
            translation {
                address 10.0.5.100
            }
        }
    }
    source {
        rule 100 {
            outbound-interface eth0
            source {
                address 10.0.5.0/24
            }
            translation {
                address masquerade
            }
        }
        rule 110 {
            outbound-interface eth0
            source {
                address 10.0.6.0/24
            }
            translation {
                address masquerade
            }
        }
    }
}
service {
    ssh {
        port 22
    }
}
system {
    config-management {
        commit-revisions 20
    }
    console {
    }
    gateway-address 10.0.17.2
    host-name vyos01-blake
    login {
        user deployer {
            authentication {
                encrypted-password $6$vH2t.BYSny.cpu$5Izlqp9WA08Ulp2.zvlwEH3lQfpuwP5E1uRK7GdJK0hN.qdmgc76QUqJsRFIKu/FNYeaM3/Khx0UVxznrSaEB.
                plaintext-password ""
            }
            level admin
        }
        user vyos {
            authentication {
                encrypted-password $1$Z3Djkc0B$q3Af6YmovVwMO8S5frV2F.
                plaintext-password ""
            }
            level admin
        }
    }
    name-server 8.8.8.8
    ntp {
        server 0.pool.ntp.org {
        }
        server 1.pool.ntp.org {
        }
        server 2.pool.ntp.org {
        }
    }
    package {
        auto-sync 1
        repository community {
            components main
            distribution helium
            password ""
            url http://packages.vyos.net/vyos
            username ""
        }
    }
    syslog {
        global {
            facility all {
                level notice
            }
            facility protocols {
                level debug
            }
        }
    }
    time-zone UTC
}


/* Warning: Do not remove the following line. */
/* === vyatta-config-version: "system@6:conntrack-sync@1:webgui@1:webproxy@1:quagga@2:qos@1:dhcp-server@4:firewall@5:zone-policy@1:ipsec@4:wanloadbalance@3:conntrack@1:nat@4:config-management@1:dhcp-relay@1:vrrp@1:cron@1:cluster@1" === */
/* Release version: VyOS 1.1.8 */
