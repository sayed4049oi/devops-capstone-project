# DevOps Capstone Project

![Build Status](https://github.com/sayed4049oi/devops-capstone-project/actions/workflows/ci-build.yaml/badge.svg)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

IBM Skills Network DevOps Capstone Accounts REST microservice. The service
provides CRUD operations for customer accounts, security headers, CORS,
containerization, Kubernetes deployment, and a Tekton delivery pipeline.

## Run locally

```bash
pip install -r requirements.txt
DATABASE_URI=sqlite:///accounts.db gunicorn --bind=0.0.0.0:8080 --log-level=info service:app
```
