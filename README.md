# TwoTierPKI

This repository documents the implementation of a practical, fully functional **two-tier Public Key Infrastructure (PKI)** consisting of a **Root CA**, an **Intermediate CA**, and a **TLS-enabled web server** configured with a properly signed certificate chain.  
The project was deployed and tested in a **Google Cloud Platform (GCP)** virtual environment and validated using Linux CLI tools.

The goal of this project was to gain hands-on experience with PKI architecture, certificate lifecycle management, TLS 1.3 configuration, and secure communication principles.

---

## ⭐ Project Overview

- **Architecture**:  
  - Root Certificate Authority (offline)  
  - Intermediate Certificate Authority  
  - Web server (nginx, TLS 1.3, full certificate chain)  
  - Client machine

- **Key achievements**:
  - Built a correct OpenSSL directory structure for both CAs  
  - Generated private keys, CSRs, CA certificates, and server certificates  
  - Implemented certificate signing workflow between Root CA and Intermediate  CA
  - Configured nginx with TLS 1.3 and modern cipher suites  
  - Inspected and verified certificate chains using CLI tools and browsers  
  - Analysed TLS 1.3 handshake (ECDHE, AES-256-GCM)

---

## 🔐 Skills Demonstrated

- Understanding of PKI trust models (Root → Intermediate → End-Entity)
- OpenSSL CA management (keys, CSRs, signing, extensions, CRL directories)
- Certificate validation and trust store operations for Linux
- TLS 1.3 configuration and debugging (`curl -vk`, `openssl s_client`)
- Secure key handling and best practices
- Deployment and networking on Google Cloud Platform (GCE)
- Practical debugging of SAN, EKU, and certificate chain issues

---

## 📚 Full Documentation

See:  
📄 `docs/documentation.md` - complete project description  
🛠️ `docs/reproducible_steps.md` - all commands with explanations  