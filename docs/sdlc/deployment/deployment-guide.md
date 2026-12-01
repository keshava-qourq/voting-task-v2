# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Web SPA Hosting | React static site (S3 + CloudFront for the SPA origin) | Static assets | CDN-served, no scaling needed | dev |
| Circle API Service | FastAPI 0.115 container | Python 3.12 (uvicorn) | Single instance; sized for a few hundred users | dev |
| PostgreSQL Database | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single managed instance | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Web_SPA_Hosting["Web SPA Hosting<br/>React static site (S3 + CloudFront for the SPA origin)"]
  n_Circle_API_Service["Circle API Service<br/>FastAPI 0.115 container"]
  n_PostgreSQL_Database["PostgreSQL Database<br/>Amazon RDS for PostgreSQL 16"]
  n_Web_SPA_Hosting -->|"HTTPS"| n_Circle_API_Service
  n_Circle_API_Service -->|"TLS (PostgreSQL wire protocol)"| n_PostgreSQL_Database
```
<!-- sdlc:auto:end topology -->
