# DNS-Based Web Application Project

## 1. Project Overview

This project is an Operating Systems course project that integrates a custom DNS infrastructure with a web application.

The project consists of three major components:

- **Frontend:** User interface and client-side application.
- **Backend:** Server-side logic and API management.
- **DNS Infrastructure:** Domain name resolution using BIND9, Unbound, and DNSSEC.

The DNS infrastructure is responsible for resolving the project's domain names and providing DNSSEC validation.

## 2. Project Architecture

```text
             User / Browser
                   |
                   v
               Frontend
                   |
                   v
                Backend
                   |
                   v
             DNS Resolution
                   |
            +------+------+
            |             |
            v             v
          BIND9         Unbound
       (Authoritative)  (Resolver)
            |             |
            +------+------+
                   |
                DNSSEC
                Validation
```

**Note:** The frontend communicates with the backend through HTTP/HTTPS APIs. DNS resolution is handled by the operating system or backend runtime. The frontend should not directly communicate with BIND or Unbound.

## 3. DNS Infrastructure

The DNS component is configured using:

| Component | Purpose |
|---|---|
| BIND9 | Authoritative DNS server |
| Unbound | Recursive DNS resolver and DNSSEC validator |
| DNSSEC | DNS response authenticity and integrity verification |

### Domain Configuration

- Test Domain: `example.test`
- DNS Server: BIND9
- DNS Resolver: Unbound
- DNSSEC: Enabled

**Important:** `example.test` is a local testing domain, not a publicly registered domain. The actual deployment domain and DNS records must be configured according to the deployment environment.

## 4. DNS Project Structure

```text
DNS_project/
│
├── .gitignore
│
└── dns/
    ├── bind/
    │   ├── Kexample.test.+
