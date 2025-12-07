# Reproducible Steps – Two-Tier PKI

This document contains all commands used throughout the project, grouped logically and with explanations, so the entire setup can be reproduced from scratch.

---

# 1. Root CA Setup

## 1.1 Create directory structure
```bash
mkdir -p rootCA/{certs,crl,newcerts,private}
chmod 700 rootCA/private
touch rootCA/index.txt
echo 1000 > rootCA/serial
```
## 1.2 Create configuration file

Use file located at `/configuration_file/root_openssl.cnf` and name it `openssl.cnf`

## 1.3 Generate Root CA private key
```bash
openssl genrsa -out private/ca.key.pem 4096
chmod 400 private/ca.key.pem
```
## 1.4 Create self-signed Root certificate
```bash
openssl req -config openssl.cnf \
    -key private/ca.key.pem \
    -new -x509 -days 3650 -sha256 \
    -extensions v3_ca \
    -out certs/ca.cert.pem

chmod 444 certs/ca.cert.pem
```
# 2. Intermediate CA Setup

## 2.1 Directory structure
```bash
mkdir -p intermediateCA/{certs,crl,csr,newcerts,private}
chmod 700 intermediateCA/private
touch intermediateCA/index.txt
echo 1000 > intermediateCA/serial
echo 1000 > intermediateCA/crlnumber
```
## 2.2 Create configuration file

Use file located at `/configuration_file/intermediate_openssl.cnf` and name it `openssl.cnf`

## 2.3 Generate intermediate private key
```bash
openssl genrsa -out intermediateCA/private/intermediate.key.pem 4096
chmod 400 intermediateCA/private/intermediate.key.pem
```
## 2.4 Create CSR for Intermediate
```bash
openssl req -config openssl.cnf \
    -new -key private/intermediate.key.pem \
    -out csr/intermediate.csr.pem

chmod 444 csr/intermediate.csr.pem
```
## 2.5 Transfer CSR to Root CA (example)
```bash
scp intermediateCA/csr/intermediate.csr.pem root@rootvm:/home/root/
```
## 2.6 Root CA signs the Intermediate certificate
```bash
openssl ca -config rootCA/openssl.cnf \
  -extensions v3_intermediate_ca \
  -days 3650 -md sha256 \
  -in intermediate.csr.pem \
  -out intermediate.cert.pem
```
# 3. Server Certificate

## 3.1 Generate server private key
```bash
openssl genrsa -out webserver.key.pem 2048
chmod 400 webserver.key.pem
```
## 3.2 Create server CSR with SAN
```bash
openssl req -new \
  -key webserver.key.pem \
  -out webserver.csr.pem \
  -subj "/CN=web.scs" \
  -addext "subjectAltName=DNS:web.scs"
```
## 3.3 Transfer CSR to Intermediate CA (example)
```bash
scp webserverCA/csr/webserver.csr.pem root@intermediatevm:/home/root/
```
## 3.4 Sign server certificate using Intermediate CA
```bash
openssl ca -config intermediateCA/openssl.cnf \
  -extensions server_cert \
  -days 825 -md sha256 \
  -in webserver.csr.pem \
  -out webserver.cert.pem
```
## 3.5 Build full certificate chain
```bash
cat webserver.cert.pem intermediate.cert.pem \
    > webserver.fullchain.pem
chmod 444 webserver.fullchain.pem
```
# 4. Web Server (nginx) Configuration

## 4.1 Install nginx & create directories
```bash
apt update
apt install -y nginx openssl
systemctl enable nginx
systemctl start nginx
mkdir -p /etc/ssl/my
chmod 700 /etc/ssl/my
cd my
```
## 4.2 Example TLS configuration
```nginx
server {
    listen 80;
    server_name web.scs;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name web.scs;

    ssl_certificate     /etc/ssl/my/webserver.fullchain.pem;
    ssl_certificate_key /etc/ssl/my/webserver.key.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        default_type text/html;
        return 200 "Secure Comunication Systems 2025!\n";
    }
}
```

```bash
ln -s /etc/nginx/sites-available/web.scs /etc/nginx/sites-enabled/
rm /etc/nginx/sites-enabled/default 2>/dev/null
```
## 4.3 Reload nginx
```bash
sudo systemctl restart nginx
```
# 5. Client Configuration

## 5.1 Add Root certificate to trusted certificates
```bash
sudo update-ca-certificates
mv ca.cert.pem ca.cert.crt
```
## 5.2 Configure hosts file
```bash
echo '10.X.X.X   web.scs' >> /etc/hosts
```
# 6. Validation

## 6.1 Verify certificate chain
```bash
openssl verify -CAfile rootCA/certs/ca.cert.pem \
  webserver.fullchain.pem
```
## 6.2 Inspect TLS handshake
```bash
openssl verify -CAfile rootCA/certs/ca.cert.pem \
  webserver.fullchain.pem
```
## 6.3 Detailed handshake analysis
```bash
openssl s_client -connect web.scs:443 -showcerts
```
