# COMSATS Lahore CS DevOps Site

Static Computer Science department website for the DevOps for Cloud Computing lab assignment. The project demonstrates Git Flow, static HTML/CSS development, Docker containerization, GitHub Actions CI/CD, GitHub Environments, and separate Render deployments.

## Assignment Scope

- Website domain: COMSATS Lahore Computer Science Department portal.
- Implementation style: honest solo implementation by the team lead.
- Repository visibility: public.
- Deployment model: three Render services mapped to three GitHub branches and environments.

## Pages

| Page | File | Content |
| --- | --- | --- |
| Home | `index.html` | Department overview, mission, highlights, navigation |
| Courses | `courses.html` | Offered courses, descriptions, semester availability |
| Faculty | `faculty.html` | Faculty profiles, designations, specializations, office hours |
| Admissions | `admissions.html` | Criteria, application steps, deadlines, degree programs |
| Contact | `contact.html` | Address, office hours, email, phone, contact form |

## Git Flow

| Branch | Purpose | Environment |
| --- | --- | --- |
| `develop` | Active development and integration | Development |
| `release` | QA/staging verification | Staging |
| `production` | Final stable release | Production |

Promotion flow:

```text
feature changes -> develop -> release -> production
```

For this solo assignment, the Git Flow branches are maintained by the team lead without claiming fake teammate commits.

## CI/CD Workflows

The repository contains separate CI and CD workflows for each environment.

| Workflow | Trigger branch | Purpose |
| --- | --- | --- |
| `CI Development` | `develop` | HTML lint, CSS lint, Docker build |
| `CI Staging` | `release` | HTML lint, CSS lint, Docker build |
| `CI Production` | `production` | HTML lint, CSS lint, Docker build |
| `CD Development` | `develop` | Trigger Render development deploy hook |
| `CD Staging` | `release` | Trigger Render staging deploy hook |
| `CD Production` | `production` | Trigger Render production deploy hook |

## GitHub Environments and Secrets

Create these GitHub Environments:

- `development`
- `staging`
- `production`

Each environment needs this secret:

```text
RENDER_DEPLOY_HOOK_URL
```

Use a different Render deploy hook URL for each environment. The production environment should be protected with required reviewer approval if available in the GitHub plan.

## Render Services

Create three Docker-based Render Web Services:

| Service name | Branch | GitHub Environment |
| --- | --- | --- |
| `comsats-cs-dev` | `develop` | `development` |
| `comsats-cs-qa` | `release` | `staging` |
| `comsats-cs-prod` | `production` | `production` |

Render settings:

- Runtime: Docker
- Repository: `hashirjutt13/comsats-cs-devops-site`
- Build source: GitHub repository branch listed above
- Deploy method: deploy hook triggered by GitHub Actions

## Run Locally

Open `index.html` directly in a browser, or serve the folder with any static server.

Run quality checks:

```bash
npm install
npm run lint
```

Run with Docker after Docker Desktop is installed:

```bash
docker build -t comsats-cs-site .
docker run -p 8080:80 comsats-cs-site
```

Then open:

```text
http://localhost:8080
```

## Submission URLs

Fill these after Render services are created:

| Item | URL |
| --- | --- |
| GitHub Repository | `https://github.com/hashirjutt13/comsats-cs-devops-site` |
| Development Website | To be added after Render setup |
| QA/Staging Website | To be added after Render setup |
| Production Website | To be added after Render setup |

## Team and Responsibility

| Name | Roll Number | Role Assigned | Web Page | Workflow Created |
| --- | --- | --- | --- | --- |
| Hashir | Add roll number | Team Lead / Sole Implementer | Home, Courses, Faculty, Admissions, Contact | CI/CD for development, staging, production |

This project is completed as an honest solo implementation with the help of Codex. No fake teammate GitHub activity is claimed.
