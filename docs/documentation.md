# Two-Tier PKI – Project Documentation

This document summarizes the implementation of a two-tier PKI along with a TLS-enabled web server, following industry best practices and focusing on reproducible, hands-on experience.

---

# 1. Introduction

The objective of this project was to design and implement a secure communication system based on **X.509 certificates**, a **hierarchical PKI**, and **TLS 1.3**.  
A two-tier CA structure (Root CA + Intermediate CA) is widely used in real-world environments because it improves security, maintainability, and separation of trust.

This project demonstrates the full certificate lifecycle:
- key generation  
- CSR creation  
- certificate signing  
- chain building  
- server configuration  
- client-side verification  

The environment was deployed on Google Cloud Platform using Debian machines.

---

# 2. Background

PKI provides authentication, integrity, and trust relationships using asymmetric cryptography.  
A two-tier PKI consists of:

- **Root CA** – highest trust anchor, kept offline  
- **Intermediate CA** – issues certificates on behalf of the root  
- **End-entity certificates** – used by servers or users  

![](../diagrams/pkiarchitecture.png)

TLS 1.3 ensures encrypted communication using modern mechanisms such as **ECDHE**, providing forward secrecy.

Although some theoretical aspects are mentioned for context, the focus of this project is the **practical workflow** of building and validating a certificate chain.

---

# 3. Implementation

## 3.1 Infrastructure

Four Debian VMs were deployed on GCP:

1. **Root CA** – offline hardened CA  
2. **Intermediate CA** – signs server certificates  
3. **Web Server** – nginx with TLS 1.3  
4. **Client** – used to test the certificate chain

![](../screenshots/infrastructure.png)

Internal DNS mapping was simulated using `/etc/hosts`.

![](../screenshots/webserverlocaldns.png)

---

## 3.2 Root CA Implementation

- Created OpenSSL directory structure (`certs`, `crl`, `newcerts`, `private`)  
![](../screenshots/rootdirectorystructure.png)
- Generated a 4096-bit RSA private key  
- Created a self-signed root certificate  
![](../screenshots/rootcert.png)
- Configured OpenSSL extensions for CA (configuration file can be found in `/configuration_files/root_openssl.cnf`):  
  - `basicConstraints = CA:TRUE`  
  - `keyUsage = keyCertSign, cRLSign`  

The root CA never signs server certificates directly - only intermediate CAs.

---

## 3.3 Intermediate CA Implementation

- Created OpenSSL directory structure  
![](../screenshots/intermediatedirectorystructure.png)
- Generated private key and CSR 
![](../screenshots/intermediatecert.png) 
- Transferred CSR securely to the Root CA  
- Root CA signed the intermediate certificate 
![](../screenshots/intermediatesigning.png) 
- Full trust chain established  
- Defined extensions for server certificates configuration file can be found in `/configuration_files/intermediate_openssl.cnf`):
  - `extendedKeyUsage = serverAuth`
  - `subjectAltName` required by browsers
  - Key Encipherment + Digital Signature

The intermediate CA is used for all operational certificate signing.

---

## 3.4 Web Server Certificate

Steps:

1. Generate server private key  
![](../screenshots/webservercert.png)
2. Create CSR with a SAN entry (`DNS:web.scs`)  
3. Intermediate CA signs the CSR 
![](../screenshots/webserversigning.png) 
4. Build **fullchain.pem** containing:
   - Server certificate  
   - Intermediate CA certificate  
![](../screenshots/webserverfullchain.png)

Nginx was configured with:
- TLS 1.3  
- Modern cipher suite (AES-256-GCM)  
- Correct certificate chain  

---

# 4. Validation

The implementation was validated through command-line tools (`openssl verify`, `curl`)

Before the TLS connection could be successfully established from the client machine, it was necessary to import the Root CA certificate into the client's trusted certificate store.  

Below is an example of the failed validation *before* importing the Root CA:

![](../screenshots/failedattempt.png)  

![](../screenshots/failedattempt2.png)  

Connection was forced (`curl -k`) but TLS session still couldn't be established:

![](../screenshots/forcedsuccess.png)

After importing the Root CA certificate into the trusted store, the certificate chain was correctly recognized:
 
![](../screenshots/successfulattempt.png)

Additional validation steps:

- `openssl verify -CAfile` confirmed proper certificate chaining  
![](../screenshots/fullchaincorrect.png)
- `curl -vk https://web.scs` confirmed:
  - TLS 1.3 handshake
  - ECDHE (X25519) key exchange with forward secrecy
  - AES-256-GCM encryption
  - Server presenting the full certificate chain
![](../screenshots/tlshandshake.png)

### TLS 1.3 Handshake Analysis
Using `curl -vk` and `openssl s_client`, the following was observed:

- Server Hello includes the certificate chain  
- ECDHE ephemeral key exchange is used  
- The server's private key **does not** derive session keys (unlike old RSA handshakes)  
- Cipher suite: `TLS_AES_256_GCM_SHA384`

![](../diagrams/tlshandshake.png)

The captured handshake confirms modern TLS security properties.

---

# 5. Conclusions

This project successfully demonstrates end-to-end deployment of a secure communication system using a two-tier PKI.  
The practical outcome replicates real-world certificate authority workflows, server certificate lifecycles, and TLS 1.3 configuration.

Possible future enhancements:
- Implement CRL distribution and automated CRL updates  
- Deploy an OCSP responder  
- Automate CA operations with scripts  
