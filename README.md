# SoundPlumb FMOD Audit Action (`soundplumb/fmod-audit-action@v1`)

This action checks Unity and FMOD audio references from disk during automated builds. It reads your scenes, prefab variants, animation clips, timelines, and compiled banks in under `1.5s`, so you do not need to open Unity or pay for a build server license.

By default, `format` is set to `"github"` and `upload-sarif` is set to `"false"`. That lets private repositories receive inline pull request comments and a summary table in `$GITHUB_STEP_SUMMARY` without hitting a `403` error from GitHub Advanced Security.

## Default Usage (Private-Repo Safe)

```yaml
- uses: soundplumb/fmod-audit-action@v1
  with:
    repo: .
  env:
    SOUNDPLUMB_LICENSE_KEY: ${{ secrets.SOUNDPLUMB_LICENSE_KEY }}
```

The step calls `soundplumb scan --repo <repo> --ci --format github --summary-out <tmp>`. Inline warnings appear right inside your build log, and the summary table is written to `$GITHUB_STEP_SUMMARY` even when a broken reference fails the job with exit code `1`.

## Opt-In SARIF (Public Repos or GHAS Orgs)

Turn on `upload-sarif` only on public repositories or inside organizations that have GitHub Advanced Security Code Scanning enabled:

```yaml
- uses: soundplumb/fmod-audit-action@v1
  with:
    repo: .
    format: sarif
    output: soundplumb.sarif
    upload-sarif: "true"
  env:
    SOUNDPLUMB_LICENSE_KEY: ${{ secrets.SOUNDPLUMB_LICENSE_KEY }}
```

When `format: sarif` and `upload-sarif: "true"`, the action runs `github/codeql-action/upload-sarif@v3` against `soundplumb.sarif`.


## Keep Your CI Token Offline

Never call `/v1/issue-cert` inside CI workflows. Create one shared offline CI token once at `https://soundplumb.mellowdata.net/license.html` and save it as `SOUNDPLUMB_LICENSE_KEY` in your repository secrets.

## Legal Notice

SoundPlumb is an unofficial third-party tool and is not affiliated with, endorsed by, or sponsored by Firelight Technologies Pty Ltd or Unity Technologies. FMOD and FMOD Studio are trademarks of Firelight Technologies Pty Ltd. Unity is a trademark or registered trademark of Unity Technologies.
