Welcome to the my openssl wiki! **not-official**

***

# 20170410 

working on branch **OpenSSL_1_0_2-stable**.

change. add -startdate and -enddate param for req.c.

eg.

`
openssl req -config openssl.cnf -key private/ca.key.pem -new -x509 -startdate 170410000000Z -enddate 470410000000Z -sha256 -set_serial 1 -extensions v3_ca -out certs/ca.cert.pem
`