# Final Submission Guide

Use this document to complete the assignment submission file after the GitHub repository and Render deployments are ready.

## Required URLs

| Field | Value |
| --- | --- |
| Group Repository URL | `https://github.com/hashirjutt13/comsats-cs-devops-site` |
| Development Environment Website URL | Add Render `comsats-cs-dev` URL |
| QA Environment Website URL | Add Render `comsats-cs-qa` URL |
| Production Environment Website URL | Add Render `comsats-cs-prod` URL |

## Team Table

| Sr # | Name | Roll Number | Role Assigned | Web Page | Workflow Created |
| --- | --- | --- | --- | --- | --- |
| 1 | Hashir | Add roll number | Team Lead / Sole Implementer | Home, Courses, Faculty, Admissions, Contact | CI/CD for development, staging, production |

## Work Completed

- Created a professional static Computer Science department website for COMSATS Lahore.
- Built five complete HTML pages with shared responsive CSS.
- Added Dockerfile using Nginx to containerize the static website.
- Added separate CI workflows for development, staging, and production.
- Added separate CD workflows for development, staging, and production.
- Used Git Flow branches: `develop`, `release`, and `production`.
- Prepared GitHub Environment structure for secure Render deploy hook secrets.
- Prepared deployment strategy for three separate Render services.

## Screenshot Checklist

Capture these screenshots before final submission:

- GitHub repository homepage.
- Branch list showing `develop`, `release`, and `production`.
- GitHub Actions page showing CI/CD workflows.
- Successful CI run for `develop`.
- Successful CI run for `release`.
- Successful CI run for `production`.
- GitHub Environments page showing `development`, `staging`, and `production`.
- Render dashboard showing three services.
- Live development website.
- Live staging website.
- Live production website.

## Manual Render Steps

1. Go to Render and create a new Web Service.
2. Connect the GitHub repository `hashirjutt13/comsats-cs-devops-site`.
3. Select Docker runtime.
4. Create service `comsats-cs-dev` from branch `develop`.
5. Create service `comsats-cs-qa` from branch `release`.
6. Create service `comsats-cs-prod` from branch `production`.
7. Copy each service deploy hook URL.
8. In GitHub repository settings, open Environments.
9. Add the matching deploy hook as `RENDER_DEPLOY_HOOK_URL` in each environment.
10. Push or rerun the matching CD workflow to trigger deployment.

## Notes for Viva or Demonstration

- CI means GitHub Actions checks code quality and Docker build before deployment.
- CD means GitHub Actions triggers Render deployment after branch updates.
- GitHub Environments keep deployment secrets separate for development, staging, and production.
- Render services are separated so every environment has an independent website URL.
- Docker makes the static website portable and consistently served by Nginx.
