### 1. Install OpenSSL

```source.sh
sudo yum install openssl-devel
```

### 2. Add OpenSSL libraries to compilation script

Add `-lssl -lcrypto`, so [m](https://github.com/rekmus/nodepp/blob/master/src/m) would look like this:

```source.sh
#!/bin/sh

echo Making npp_app...

g++ npp_app.cpp \
../lib/npp_eng.c ../lib/npp_lib.c ../lib/npp_usr.c \
-I. -I../lib \
-lssl -lcrypto \
-lrt \
-s -O3 \
-o ../bin/npp_app
```

### 3. Get a certificate and the key pair

[Let's Encrypt](https://letsencrypt.org/) is a good place to get one for free. Their certs are accepted by all popular browsers.

### 4. Update configuration

Set *certFile*, *keyFile* and optionally *certChainFile* in `$NPP_DIR/bin/silgy.conf`:

```
certFile=/etc/letsencrypt/live/example.com/fullchain.pem
certChainFile=/etc/letsencrypt/live/example.com/chain.pem
keyFile=/etc/letsencrypt/live/example.com/privkey.pem
```
