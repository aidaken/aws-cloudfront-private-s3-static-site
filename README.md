# Secure Static Website Hosting  
## CloudFront + Private S3 Origin (OAC)

This project demonstrates a **production-inspired pattern** for hosting a static website where **Amazon S3 remains private** and **Amazon CloudFront is the only public entry point**.

The goal is to show not just *how* to deploy a static site, but *how to do it securely, correctly, and defensibly* in a real-world cloud environment.

## Real-world problem

Teams often need to host static content such as:
- landing pages,
- documentation sites,
- internal tools,
- personal or company portfolios.

The requirements are usually the same:
-  fast global delivery,
-  HTTPS by default,
- ️ minimal attack surface,
-  simple operational model (simple over complex).

From what I read, the common beginner approach is enabling **S3 Static Website Hosting** and making the bucket public.  
While functional, in my opinion this approach has clear downsides:
- the bucket must be publicly accessible,
- the website endpoint is HTTP-only,
- there is limited centralized control over security and caching.

From a security and production standpoint, this is often unacceptable.


## Solution 

This project implements a more secure and production-aligned solution:

- **Amazon S3** stores static files and remains a **private origin**
- **Amazon CloudFront** is the **only public-facing component**
  - enforces HTTPS,
  - provides global edge caching,
  - handles compression and cache behavior

- **Origin Access Control (OAC, SigV4)** ensures that:
  - S3 objects can be read **only by CloudFront**
  - access is restricted to **a single CloudFront distribution**
- An explicit **S3 bucket policy** enforces least privilege using `AWS:SourceArn`

This pattern is commonly recommended by AWS for secure static site delivery.

---

## Architecture

**Request flow:**

Client
  |
CloudFront (HTTPS, edge cache, redirect-to-https)
  |
S3 REST endpoint (private, encrypted)
  |

**Key architectural decisions:**

- The CloudFront origin uses the **S3 REST endpoint**, not the S3 website endpoint  
- This allows the bucket to stay private
- **S3 Block Public Access** remains fully enabled at all times
- Access control is enforced at the policy level, not through public ACLs
- Encryption at rest is handled with **SSE-S3**

This keeps the architecture simple while still aligning with real production practices.

---

## What this project demonstrates (skillswise)

**Amazon S3**
- private bucket configuration
- server-side encryption
- policy-based access control

**Amazon CloudFront**
- secure HTTPS delivery
- cache behavior configuration
- compression and protocol enforcement
- cache invalidation workflow

**Security & IAM**
- least-privilege design
- origin isolation using OAC (SigV4)
- tight coupling between CloudFront and S3 via `AWS:SourceArn`

**Observability**
- basic CloudWatch alarms for:
  - `4xxErrorRate` (client errors / broken paths / bots)
  - `5xxErrorRate` (origin or distribution issues)

---

## Validation (what I checked)

To ensure the setup behaves correctly, I explicitly validated the following:

- **Origin isolation**  
  Direct access to S3 objects returns `403 AccessDenied`

- **Correct content delivery**  
  Requests through CloudFront return `200 OK`

- **CDN caching behavior**  
  `x-cache` transitions from `Miss` to `Hit`, and the `age` header increases

- **HTTPS enforcement**  
  HTTP requests are redirected to HTTPS (`301`)

- **Update workflow**  
  Content changes are propagated using **targeted cache invalidation** (`/index.html`)

Detailed commands and outputs are documented in `notes/validation.md`, with supporting screenshots in `/screenshots`.

---

## Cost awareness and cleanup

The project was built with cost control in mind:
- CloudFront cost setup to limit edge locations
- minimal test traffic
- no unnecessary services for this project (WAF, Lambda@Edge, CI/CD)

All AWS resources were **fully deleted after validation**.  
A step-by-step cleanup runbook is included in `notes/cleanup.md`.

---

## Repository structure

- `website/` — super minimal static HTML content
- `config/` — sanitized example JSON configurations (no real IDs)
- `notes/` — validation evidence and cleanup procedures
- `screenshots/` — visual proof of correct behavior

---

## Author

**Aidar Kenzhebaev**  
Computer Science student focused on **Cloud Engineering and Security**

