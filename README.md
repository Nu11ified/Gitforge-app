# GitForge

GitForge is a multi-tenant Git hosting platform built for teams that work with both code and large binary assets. It stores git objects in Cloudflare R2 instead of the local filesystem, making the server layer stateless and horizontally scalable. It speaks the standard Git Smart HTTP protocol and Git LFS protocol, so existing git clients work without modification.

## Features

- **Git hosting** with Smart HTTP transport (clone, push, fetch)
- **Git LFS** for large file storage, backed by Cloudflare R2
- **Role-based access control** with path-level and branch-level granularity
- **Asset locking** with heartbeat-based expiry and push enforcement
- **Pull requests** with reviews, status checks, and merge enforcement
- **CI/CD pipelines** with YAML definitions and approval gates
- **Multi-tenant** with per-tenant isolation across all data
- **Audit logging** for compliance and traceability
- **Plan-based limits** for storage, seats, repos, and pipeline minutes
- **Web UI** (Next.js) for browsing repos, managing PRs, and administration
- **Desktop client** (Electron) for local asset caching and selective sync

## Open Source Assets

- **Typescript SDK** https://github.com/Nu11ified/gitforge-ts-sdk
- **Python SDK** https://github.com/Nu11ified/gitforge-py-sdk
- **Go SDK** https://github.com/Nu11ified/gitforge-go-sdk
- **Gitforge CLI** https://github.com/Nu11ified/gitforge-cli

## Architecture

- **Backend**: Bun HTTP server
- **Storage**: Cloudflare R2 (git objects and LFS objects)
- **Database**: PostgreSQL (refs, metadata, policies, audit log)
- **Cache**: Redis
- **Web**: Next.js with Tailwind CSS

## Installation

GitForge is closed source. This repository is for issue tracking, feature requests, and release downloads.

Hosted instances and self-hosted deployment options will be documented here as they become available.

## Reporting Issues

If you run into a bug or have a feature request, please [open an issue](https://github.com/Nu11ified/Gitforge-app/issues/new).

When reporting a bug, include:

- What you were trying to do
- What happened instead
- Steps to reproduce, if possible
- Any relevant error messages or logs

## License

Proprietary. All rights reserved.
