# Awesome Flask Deployment [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for deploying Flask applications to production —
> WSGI servers, reverse proxies, process managers, containers, HTTPS, scaling,
> monitoring, and the guides that tie them together.

Most Flask tutorials stop at `flask run`. This list is about everything *after*
that: getting a Flask app served reliably, securely, and repeatably in
production. The step-by-step guides come from
**[flask-deployment.com](https://flask-deployment.com)**; the rest point to the
canonical docs for each tool.

## Contents

- [Start Here](#start-here)
- [WSGI Servers](#wsgi-servers)
- [Reverse Proxies](#reverse-proxies)
- [Process Management](#process-management)
- [Containers](#containers)
- [HTTPS & TLS](#https--tls)
- [Configuration & Secrets](#configuration--secrets)
- [Databases & Migrations](#databases--migrations)
- [Static & Media Files](#static--media-files)
- [Performance & Scaling](#performance--scaling)
- [Background Jobs](#background-jobs)
- [Monitoring, Logging & Backups](#monitoring-logging--backups)
- [CI/CD](#cicd)
- [Hosting & Platforms](#hosting--platforms)
- [Checklists](#checklists)
- [Troubleshooting](#troubleshooting)
- [Templates & Tools](#templates--tools)

## Start Here

- [Flask — Deploying to Production](https://flask.palletsprojects.com/en/stable/deploying/) — the official deployment overview.
- [Deploy Flask with Nginx + Gunicorn](https://flask-deployment.com/deploy/deploy-flask-with-nginx-plus-gunicorn-step-by-step-guide) — the canonical single-server stack, end to end.
- [Deploy Flask on an Ubuntu VPS](https://flask-deployment.com/deploy/deploy-flask-on-ubuntu-vps-step-by-step) — from a bare server to a running app.
- [Flask Production Starter](https://github.com/flask-deployment/flask-production-starter) — a ready-made baseline repo (Gunicorn + Nginx + systemd + Docker).

## WSGI Servers

- [Gunicorn](https://gunicorn.org/) · [docs](https://docs.gunicorn.org/) — the most common WSGI server for Flask on Linux.
- [Waitress](https://docs.pylonsproject.org/projects/waitress/) — pure-Python WSGI server; works on Windows.
- [uWSGI](https://uwsgi-docs.readthedocs.io/) — powerful, feature-rich, steeper learning curve.
- [Gunicorn vs Waitress for Flask](https://flask-deployment.com/reference/gunicorn-vs-waitress-for-flask-production) — how to choose.
- [Gunicorn performance tuning](https://flask-deployment.com/optimize/flask-gunicorn-performance-tuning-guide) — workers, threads, worker classes.

## Reverse Proxies

- [Nginx](https://nginx.org/en/docs/) — the standard reverse proxy in front of Gunicorn.
- [Caddy](https://caddyserver.com/docs/) — automatic HTTPS out of the box.
- [Nginx reverse proxy for Flask, explained](https://flask-deployment.com/reference/nginx-reverse-proxy-for-flask-explained).
- [Nginx performance tuning](https://flask-deployment.com/optimize/flask-nginx-performance-tuning-guide) — gzip, caching, keepalive, buffers.

## Process Management

- [systemd](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — keep Gunicorn running and start it on boot.
- [Supervisor](http://supervisord.org/) — alternative process control system.
- [systemd basics for Flask](https://flask-deployment.com/reference/systemd-basics-for-flask-deployments).
- [systemd + Gunicorn service setup](https://flask-deployment.com/deploy/flask-systemd-plus-gunicorn-service-setup).

## Containers

- [Docker](https://docs.docker.com/) · [Docker Compose](https://docs.docker.com/compose/).
- [Flask + Docker production setup](https://flask-deployment.com/deploy/flask-plus-docker-production-setup-complete-guide).
- [Flask + Docker Compose production setup](https://flask-deployment.com/deploy/flask-plus-docker-compose-production-setup).

## HTTPS & TLS

- [Let's Encrypt](https://letsencrypt.org/docs/) · [Certbot](https://certbot.eff.org/) — free, automated certificates.
- [Set up HTTPS for Flask (Nginx + Let's Encrypt)](https://flask-deployment.com/deploy/how-to-set-up-https-for-flask-nginx-plus-lets-encrypt).
- [Domain & DNS setup for production](https://flask-deployment.com/deploy/flask-domain-and-dns-setup-for-production).

## Configuration & Secrets

- [Flask — Configuration handling](https://flask.palletsprojects.com/en/stable/config/).
- [Flask production config basics](https://flask-deployment.com/deploy/flask-production-config-basics).
- [Config environments: dev vs staging vs production](https://flask-deployment.com/reference/flask-config-environments-dev-vs-staging-vs-production).
- [Environment variables & secrets](https://flask-deployment.com/deploy/flask-environment-variables-and-secrets-setup).

## Databases & Migrations

- [SQLAlchemy](https://docs.sqlalchemy.org/) · [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/).
- [Flask-Migrate](https://flask-migrate.readthedocs.io/) (Alembic) — schema migrations.
- [PostgreSQL docs](https://www.postgresql.org/docs/).
- [Flask + PostgreSQL production setup](https://flask-deployment.com/deploy/flask-plus-postgresql-production-setup).

## Static & Media Files

- [WhiteNoise](https://whitenoise.readthedocs.io/) — serve static files from the app when you can't use Nginx.
- [Static vs media files, explained](https://flask-deployment.com/reference/flask-static-vs-media-files-explained).
- [Static & media files in production](https://flask-deployment.com/deploy/flask-static-and-media-files-production-setup).

## Performance & Scaling

- [Scaling basics for small apps](https://flask-deployment.com/optimize/flask-scaling-basics-for-small-apps).
- [Caching basics for production](https://flask-deployment.com/optimize/flask-caching-basics-for-production) · [Redis](https://redis.io/docs/).
- [Zero-downtime deploys (Gunicorn reload strategy)](https://flask-deployment.com/optimize/zero-downtime-flask-deployment-gunicorn-reload-strategy).

## Background Jobs

- [Celery](https://docs.celeryq.dev/) — distributed task queue.
- [RQ (Redis Queue)](https://python-rq.org/) — simpler Redis-backed queue.
- [Background jobs & task queue basics](https://flask-deployment.com/optimize/flask-background-jobs-and-task-queue-basics).

## Monitoring, Logging & Backups

- [Sentry for Flask](https://docs.sentry.io/platforms/python/integrations/flask/) — error tracking.
- [Production logging setup](https://flask-deployment.com/optimize/flask-production-logging-setup).
- [Monitoring & error tracking setup](https://flask-deployment.com/optimize/flask-monitoring-and-error-tracking-setup).
- [Backup & recovery basics](https://flask-deployment.com/optimize/flask-backup-and-recovery-basics).

## CI/CD

- [GitHub Actions](https://docs.github.com/en/actions).
- [Flask CI/CD deployment pipeline basics](https://flask-deployment.com/deploy/flask-ci-cd-deployment-pipeline-basics).

## Hosting & Platforms

- [Fly.io](https://fly.io/docs/) · [Render](https://render.com/docs) · [Railway](https://docs.railway.app/) — modern PaaS options.
- [DigitalOcean](https://docs.digitalocean.com/) — VPS / droplets.
- [PythonAnywhere](https://help.pythonanywhere.com/) — beginner-friendly Python hosting.

## Checklists

- [Flask production checklist (everything you must do)](https://flask-deployment.com/checklist/flask-production-checklist-everything-you-must-do).
- [Security checklist](https://flask-deployment.com/checklist/flask-security-checklist) · [HTTPS & domain checklist](https://flask-deployment.com/checklist/flask-https-and-domain-checklist).
- [flask-deployment-checklist](https://github.com/flask-deployment/flask-deployment-checklist) — a copy-pasteable launch checklist repo.

## Troubleshooting

- [Fix Flask 502 Bad Gateway](https://flask-deployment.com/fix-issues/fix-flask-502-bad-gateway-step-by-step-guide).
- [Nginx not connecting to Gunicorn (connection refused)](https://flask-deployment.com/fix-issues/fix-nginx-not-connecting-to-gunicorn-connection-refused).
- [Gunicorn service failed to start](https://flask-deployment.com/fix-issues/flask-gunicorn-service-failed-to-start).
- [HTTPS not working after Certbot](https://flask-deployment.com/fix-issues/flask-https-not-working-after-certbot).
- [Static files not loading in production](https://flask-deployment.com/fix-issues/flask-static-files-not-loading-in-production).

## Templates & Tools

- [Flask Production Starter](https://github.com/flask-deployment/flask-production-starter) — Gunicorn + Nginx + systemd + Docker baseline.
- [Cookiecutter Flask](https://github.com/cookiecutter-flask/cookiecutter-flask) — opinionated Flask project template.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first. Keep entries production-focused, alphabetical within reason, and prefer canonical/official sources.
