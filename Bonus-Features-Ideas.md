1. Implement load-balancing among multiple servers for reverse-proxy. The reverse-proxy would let us load-balance requests among multiple servers (presumably offering up the same content). The example configuration would be: 

```
# Multiple threads could request different remote hosts
# localhost:2020/reverse_proxy/static/file1.txt
# localhost:2020/reverse_proxy/status

path /reverse_proxy ReverseProxyHandler {
    load_balance {
        remote_server {
            # Remote host can be a full URI or an IP address
            remote_host localhost
            remort_port 4242
        }

        remote_server {
            remote_host localhost
            remort_port 4242
        }
    }
}
```