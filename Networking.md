# Networking

Only the temporary torrent selector is intended to be reachable outside the container.

The Compose file publishes only:

```text
8001/tcp  Temporary torrent selector
```

qBittorrent uses `8080/tcp` internally and must not be exposed.

When `PUBLIC_BASE_URL` is empty, the service attempts to determine the public
host through several external IP services. If those fail, it uses the local
network address and finally `localhost`.

Public torrent selection requires:

- TCP `8001` allowed by the cloud network or security list.
- TCP `8001` allowed by the host firewall.
- TCP `8001` allowed by any `Docker-USER` firewall rules.
- The Compose port mapping active.
- A currently active selection listener.

Do not add a reverse proxy, placeholder server, or additional public port
without confirming the application's actual listener and threat model.
