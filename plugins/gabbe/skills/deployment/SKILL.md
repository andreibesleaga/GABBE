---
name: deployment
description: "Check a release before and after it ships - pipeline health, container and IaC scans, environment variables, migrations, staging smoke tests, rollback plan. Use when you prepare, review or run a deployment to staging or production."
license: CC-BY-SA-4.0
metadata:
  source: "agents/skills/ops/deployment.skill.md"
  tags: "ops"
  core: "true"
  context_cost: "medium"
---
# Deployment Skill

## Goal
Ensure software is deployed safely, securely, and repeatably. Verify CI/CD pipeline health, container security, environment configuration, and rollback readiness before any production deployment.

## Steps

1. **Pre-deployment checklist**
   ```
   [ ] All tests passing (integrity-check.skill completed)
   [ ] SECURITY_CHECKLIST.md completed
   [ ] No critical CVEs in dependencies
   [ ] Environment variables documented and configured
   [ ] Database migrations reviewed and tested
   [ ] Rollback plan documented
   [ ] Monitoring and alerting in place
   ```

2. **Verify CI/CD pipeline**
   Read the workflow files and check the order of the jobs:
   - the test job sets up the project, then runs the tests, the type check, the linter and the security scan;
   - the build job starts only after the tests pass, and scans the image it built;
   - the staging job starts only after the build, and a person approves it.

3. **Docker container security check**
   Read the image definition and check each line:
   - the base image has a fixed version (not a moving tag);
   - the work runs as a non-root user, created in the image;
   - only the files the program needs are copied in, owned by that user;
   - dependencies come from the lockfile, without development dependencies;
   - one port and one start command.

   Then scan the finished image with the project's scanner (for example Trivy), for findings rated high or critical.

4. **IaC security check** (if applicable)
   Scan the Terraform and Kubernetes files with the project's scanner (for example Checkov or Kubesec).

5. **Environment configuration**
   - Every variable the program needs is documented, without its value.
   - Production values are in the secret store of the platform.
   - No value is written in the pipeline or in the compose file.

6. **Database migration execution** (before deploying new code). Show the exact command and the target database, and run it only after the human confirms.
   ```bash
   # Run migrations BEFORE deploying new code (backward compatible)
   # This ensures rollback is possible without data issues
   # Record here: the exact command of the project's own migration tool, and the target database
   ```

   **Python images:** the same checks; use a slim base image with a fixed version.

7. **Deploy to staging first**
   ```bash
   # Blue-Green or rolling deployment
   # Run smoke tests after staging deploy

   # Smoke test examples: GET /health and GET /api/v1/ping on the staging address answer 200
   ```

8. **Smoke tests after deployment**
   ```typescript
   // tests/smoke/health.spec.ts
   test('health check returns 200', async ({ request }) => {
     const response = await request.get('/health');
     expect(response.status()).toBe(200);
     const body = await response.json();
     expect(body.status).toBe('ok');
   });

   test('authentication endpoint accepts requests', async ({ request }) => {
     const response = await request.post('/auth/login', {
       data: { email: 'test@example.com', password: 'wrong' }
     });
     expect(response.status()).toBe(401); // refused, as it should be
   });
   ```

9. **Production deployment gate**
   - Requires human approval (configured in CI/CD environment protection rules)
   - Propose the version tag `v[semver]` and the text of the GitHub Release; the human makes them, or the request asked for them
   - For the go/no-go decision before this step see `release-validation.skill`

10. **Post-deployment verification**
    ```bash
    # Verify production health
    # GET /health on the production address answers 200

    # Check error rates in monitoring (Sentry, Datadog, etc.)
    # Verify no sudden spike in error rate after deploy
    # Verify response times are within baseline

    # If error rate spikes: propose the rollback command at once and run it after the human confirms
    ```
    For a full post-deploy verification (canary, p95, scripted journey) see `production-verifier.skill`.

11. **Rollback plan** (rollback commands are run only after the human confirms, or as the approved plan says)
    ```bash
    # Document before deploying:
    # 1. Previous stable version: v1.2.3
    # 2. Rollback command: the command for your platform
    # 3. Database: were there migrations? Can they be rolled back?
    # 4. Cache: does rollback require cache flush?
    # 5. Decision maker: who approves the rollback call?

    # Rollback: start the previous version (v1.2.3) again
    ```

## Constraints
- NEVER deploy to production without first deploying and testing on staging
- NEVER skip container security scan in CI/CD pipeline
- NEVER write a secret in the pipeline definition
- Production deployment ALWAYS requires human approval
- Always have a tested rollback plan before deploying

## Output Format
Deployment checklist completion + CI/CD pipeline verification + staging test results + production deployment confirmation or rollback if issues found.

## Limits and safety
- Production deploy and migration commands are proposed with the exact text and run only when the human says "deploy now" in that request.
- If your platform provides branch protection or required reviewers on workflow files, use it, so a change to the pipeline cannot skip the scans; report an edit that removes a scan step.
- A migration that runs before the new code must work with both the old and the new code; check this before the deploy.
- Staging uses its own database and credentials; confirm that smoke tests cannot reach production data.
- Remove printed environment variables and keys from log excerpts before quoting them.
