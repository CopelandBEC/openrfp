# Hosted app: paused 2026-12-29

The code is unchanged. Only the hosted deployment is paused.

## What was done

- Vercel project `openrfp` paused (production domains return
  `503 DEPLOYMENT_PAUSED`).
- Vercel project disconnected from this GitHub repository, so pushes and pull
  requests no longer deploy.
- The "Purge stale guests" GitHub Actions workflow disabled.
- The repository's website link (`https://openrfp.tools`) removed.

Domains, environment variables and the database were not deleted.

## To resume

1. Supabase: if the project is paused, restore it. A free-tier project that
   stays paused too long (90 days at the time of writing) cannot be restored in
   place; download its backup and create a new project, then run
   `supabase/schema.sql` and follow [DEPLOYING.md](DEPLOYING.md).
2. Merge dependency security updates that piled up.
3. Vercel: Settings -> Git, reconnect `CopelandBEC/openrfp`. Check the
   environment variables still apply.
4. Vercel: Settings -> General -> Resume Project, then deploy the current
   `main` (resuming alone serves the old build).
5. `gh workflow enable "Purge stale guests"`
6. Restore the repository's website link and remove the README notice.
7. Check that the domain and provider keys (Fireworks, Resend, Turnstile) are
   still valid.
