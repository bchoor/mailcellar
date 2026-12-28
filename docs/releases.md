# Releases

MailCellar uses SemVer `v0.MINOR.PATCH` tags, cut by `lumen-ship release` (Lumen's shared release command, `@columenlabs/lumen-ship`, pinned in `package.json`; config `lumen-ship.json`, prompt `.github/release-prompt.md`) from `.github/workflows/release.yml` on OpenShip's runner, the same way as columenlabs/edgedesk.

- **Patch**: automatic. Once 10 pull requests (repo variable `RELEASE_EVERY`) have merged since the last tag, or on the first merge 7 days after it, the next merge to `main` cuts a patch. Claude writes its Key takeaways from the pull requests (secret `ANTHROPIC_API_KEY`); the list of pull requests follows. On by default; set the repo variable `RELEASE_ON_MERGE` to `false` to pause it.
- **Minor**: by hand, for a milestone (phase 1 done, phase 2 done). Write `docs/releases/v0.X.0.md` first, merge it, then run the Release workflow with `bump: minor`.
- **Notes**: re-applies a minor's notes file to its release.
- **Run workflow**: dry run by default; untick it to cut for real.
- **What's new**: after each release, `lumen-ship` commits its Key takeaways to `apps/web/changelog.json` (`changelog: vX` on main), and the release's tag goes on that commit, which Workers Builds deploys. The status bar shows the newest version and the deployed commit (`v0.0.1 · 9dadc7b`); its drawer lists each release's Key takeaways only, never PR titles.

Setup: none. Releases count from the newest `v0.*` tag.

Deploys are separate: Cloudflare Workers Builds is connected to this repo and deploys every push to `main` to the Worker's custom domain (build `bun install --frozen-lockfile && bun run build`, deploy `bunx wrangler deploy`). Cloudflare manages its own build token, so no Cloudflare token lives in GitHub. Edit it under the Worker's Settings > Builds.
