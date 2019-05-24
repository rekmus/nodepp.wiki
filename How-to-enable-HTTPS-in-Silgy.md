### 1. Install OpenSSL

```source.sh
sudo yum install openssl-devel
```

### 2. Add OpenSSL libraries to compilation script

Add `-lssl -lcrypto`, so [m](https://github.com/silgy/silgy/blob/master/src/m) would look like this:

```source.sh
#!/bin/sh

echo Making silgy_app...

g++ silgy_app.cpp \
../lib/silgy_eng.c ../lib/silgy_lib.c ../lib/silgy_usr.c \
-I. -I../lib \
-lssl -lcrypto \
-lrt \
-s -O3 \
-o ../bin/silgy_app
```

### 3. Get a certificate and the key pair

[Let's Encrypt](https://letsencrypt.org/) is a good place to get one for free. Their certs are accepted by all popular browsers.

### 4. Update configuration

Set *certFile*, *keyFile* and optionally *certChainFile* in `$SILGYDIR/bin/silgy.conf`:

```
certFile=/etc/letsencrypt/live/example.com/fullchain.pem
certChainFile=/etc/letsencrypt/live/example.com/chain.pem
keyFile=/etc/letsencrypt/live/example.com/privkey.pem
```
