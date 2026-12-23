# Deployment

- Guide: [docs/deployment.md](https://github.com/VectoDE/ExpressJS-Template/blob/main/docs/deployment.md)
- Docker: `cp .env.example .env`, set the secrets, then `docker compose up -d --build`.
- The image runs as a non-root user and exposes health and readiness probes.
- Releases are made from `main` only: a version pull request is merged, the **Tag release** workflow signs the
  tag automatically and **Release** publishes the source archive, SBOM, checksums, provenance and the GHCR image.
- Live demo: <https://expressjs-template-demo.vectode.workers.dev/> (Cloudflare Workers, data resets hourly).

Check a download or image with
`gh attestation verify <file> --repo VectoDE/ExpressJS-Template` or
`gh attestation verify oci://ghcr.io/vectode/expressjs-template:<version> --repo VectoDE/ExpressJS-Template`.
