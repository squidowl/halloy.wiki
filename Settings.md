# ZNC example
Here is an example configuration for connecting to a ZNC server.

```yaml
  libera:
    nickname: znc-user/znc-network
    server: znc.example.com
    port: 6667
    password: your-password
    use_tls: true
```

# Allow invalid certificates
The following configuration allows for the acceptance of invalid certificates.

```yaml
  libera:
     # [..] server settings
     dangerously_accept_invalid_certs: true
```