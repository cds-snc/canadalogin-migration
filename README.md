# CanadaLogin - Migration web application

A modern and accessible web application that allows users to link their existing sign-in method for a participating Government of Canada service to their CanadaLogin account. Built with a React front-end using the [GC Design System](https://github.com/cds-snc/gcds-components), and a supporting FastAPI back-end API that integrates with IBM Verify SaaS (IdP) to handle authentication, account linking and the return to the participating service.

## Architecture
This solution follows a BFF (backend for frontend) architectural pattern:
- Frontend: React-based SPA
- Backend: FastAPI Python service
- Authentication and Identity Store: IBM Security Verify CIAM SaaS
- Infrastructure (AWS): ECS, ECR, ALB, Secrets Manager, CloudFront, Route 53, WAF, CloudWatch

### Local Development Setup

1. Clone the repository:
```bash
git clone https://github.com/cds-snc/canadalogin-migration.git
```

### Running the Application Locally
For container-based development, open the repository in VS Code and select
**Dev Containers: Reopen in Container**. The devcontainer uses the same pinned
Python Bookworm image as the [user self-service webapp](https://github.com/cds-snc/canadalogin-user-selfservice-webapp/blob/main/.devcontainer/devcontainer.json)
and installs backend development and frontend dependencies automatically.

#### 1. Run the backend
- See the [backend README](backend/README.md)
#### 2. Run frontend
- See the [frontend README](frontend/README.md)

### Legacy Language Sync
- After legacy IDP callback, users are redirected to `/{lang}/link/lang-sync`.
- The frontend page calls `https://lang-canada.fjgc-gccf.gc.ca/v1/lang` in the browser with credentials to resolve language.
- If the language service call fails, the app falls back to session/URL language (`en` default).

### OpenAPI Spec

Generate and update the checked-in backend OpenAPI spec:

```bash
make generate-openapi
```

This writes `backend/openapi/openapi.json`.

It is important to keep this up to date.

### Additional Documentation
- [CSRF protection and code walkthrough](docs/developer_guides/csrf_protection.md)
- [IBM Verify Documentation](https://docs.verify.ibm.com/verify/reference/overview)

### Other CanadaLogin Repos
- [CanadaLogin Terraform Repo (AWS Deployment)](https://github.com/cds-snc/gc-signin-terraform)
- [IBM Tenant Configuration Repo](https://github.com/cds-snc/gc-signin-ibm-configuration)
- [CanadaLogin Static website](https://github.com/cds-snc/canadalogin-static-website)

Some repository names and operational identifiers still use `gc-signin`; retain these names when following setup and deployment instructions.

### AWS Deployment
See the [CanadaLogin Terraform repo](https://github.com/cds-snc/gc-signin-terraform) for infrastructure and deployment details.
