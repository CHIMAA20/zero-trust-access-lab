# zero-trust-access-lab
# Zero Trust Access Implementation with Teleport

## Project Overview
I built a secure access gateway for a PostgreSQL database to replace static passwords with identity-based certificates. This implements a "Zero Trust" architecture where access is granted based on who you are, not just having a password.

## Architecture
* **Host:** Linux Virtual Machine (Ubuntu)
* **Access Plane:** Teleport (Community Edition)
* **Database:** PostgreSQL
* **Security Protocol:** mTLS (Mutual TLS) & x.509 Certificates

## What I Have Built So Far
1.  **Server Hardening:** Configured `systemd` services for auto-healing and persistence.
2.  **Secure Login:** Implemented 2FA (OTP) for administrative access.
3.  **Database Connection:** Bridged the Teleport Proxy to a local Postgres instance.

## Challenges Solved
* **Certificate Errors:** Solved x509 "Unknown Authority" errors by explicitly defining `SSL_CERT_FILE` environment variables.
* **Service Persistence:** Created custom `systemd` unit files to ensure the auth service restarts automatically on crash.

## Next Steps
* [ ] Implement RBAC (Create a 'Read Only' developer role).
* [ ] Integrate HashiCorp Vault for secret rotation.
