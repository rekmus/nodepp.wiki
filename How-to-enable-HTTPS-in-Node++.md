## 1. Install OpenSSL

### Linux

```source.sh
sudo yum install openssl-devel    # RH

# or

sudo apt install libssl-dev       # Ubuntu
```

For other distributions see our [cheat sheets](https://nodepp.org/docs/cheat_sheets).

### Windows

Surprisingly, development setup on Windows isn't as simple as on Linux, where we have package managers and everything happens with one or two easy commands.

Additional complication comes from the lack of standard system paths for include files and static libraries.

To make things as smooth as possible, I prepared two downloads that are ready-to-use boilerplates.

See [Windows setup](https://nodepp.org/docs/windows_setup).

## 2. Define `NPP_HTTPS` in `npp_app.h`:

```source.c++
#define NPP_HTTPS
```

## 3. Get a certificate and the key pair

[Let's Encrypt](https://letsencrypt.org) is a good place to get one for free. Their certs are accepted by all popular browsers.

## 4. Update configuration

Set *certFile*, *keyFile* and optionally *certChainFile* in `$NPP_DIR/bin/npp.conf`:

```
certFile=/etc/letsencrypt/live/example.com/fullchain.pem
certChainFile=/etc/letsencrypt/live/example.com/chain.pem
keyFile=/etc/letsencrypt/live/example.com/privkey.pem
```

## Tutorial

Complete step-by-step tutorial, including Let's Encrypt instructions, is available here:

[Putting your web application online – Part 4 – HTTPS](https://nodepp.org/docs/tutorials/putting_app_online_4).
