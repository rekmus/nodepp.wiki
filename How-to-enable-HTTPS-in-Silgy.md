1. If you haven't done so, install OpenSSL:

    ```
    sudo yum install openssl-devel
    ```

2. Get a certificate and set *certFile*, *keyFile* and optionally *certChainFile* in silgy.conf. [Let's Encrypt](https://letsencrypt.org/) is a good place to get one for free. Their certs are accepted by all popular browsers.

3. Add OpenSSL libraries to [m](https://github.com/silgy/silgy/blob/master/src/m), so it would look like this:

    ```
    g++ silgy_app.cpp \
    ../lib/silgy_eng.c ../lib/silgy_lib.c ../lib/silgy_usr.c \
    -s -O3 \
    -lssl -lcrypto \
    -o ../bin/silgy_app
    ```

