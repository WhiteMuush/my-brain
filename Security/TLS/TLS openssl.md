Theme: [[TLS]]

# TLS openssl

## A site's certificate: subject, issuer, dates

```bash
openssl s_client -connect <site>:443 -servername <site> </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

## Read a local certificate

```bash
openssl x509 -in cert.pem -noout -text
```

## Expiry date, and alert if less than 30 days left

```bash
openssl x509 -in cert.pem -noout -enddate
openssl x509 -in cert.pem -noout -checkend 2592000
```

## Verify the chain

```bash
openssl verify -CAfile ca.pem -untrusted intermediate.pem cert.pem
```

## Check that the key matches the certificate (two identical sums)

```bash
openssl x509 -in cert.pem -noout -pubkey | sha256sum
openssl pkey -in key.pem -pubout | sha256sum
```

## Create a key and a certificate signing request (CSR)

```bash
openssl req -new -newkey rsa:4096 -nodes -keyout key.pem -out req.csr \
  -subj "/CN=<domain>" -addext "subjectAltName=DNS:<domain>"
```

## Self-signed certificate for a test

```bash
openssl req -x509 -newkey rsa:4096 -sha256 -days 365 -nodes \
  -keyout key.pem -out cert.pem \
  -subj "/CN=<domain>" -addext "subjectAltName=DNS:<domain>"
```
