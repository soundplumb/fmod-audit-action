# SoundPlumb FMOD Audit Action (`soundplumb/fmod-audit-action@v1`)

This GitHub Action runs SoundPlumb against Unity and FMOD Studio project files during CI builds without opening Unity or consuming a Unity build seat. It catches broken event references (preventing runtime `EventNotFoundException`) and duplicate FSB5 bank audio bloat on pull requests. Verified cold scan times range from `0.5s` to `0.7s` on small projects (`0.59s` on `aarthificial-unity/foundations`, `0.68s` on `fmod/unity-feature-demo`) to `4.75s` cold and `1.34s` warm on the 91k-file benchmark fixture.

Headless CI mode (`--ci`) requires a **Studio + CI ($249/yr, 1 active repo)** or **Agency ($499/yr, unlimited client repos)** token in `SOUNDPLUMB_LICENSE_KEY`. Running without a valid token exits with code `3`. To evaluate SoundPlumb without a license key, install the Free Trial CLI locally via Scoop, Homebrew, or `install.sh` from [soundplumb/soundplumb](https://github.com/soundplumb/soundplumb) or [https://soundplumb.mellowdata.net](https://soundplumb.mellowdata.net).

Documentation: [CI & Perforce guide](https://soundplumb.mellowdata.net/docs/ci) · [GUID Math & Shared Banks](https://soundplumb.mellowdata.net/docs/guids-and-banks) · [CLI Releases](https://github.com/soundplumb/soundplumb/releases).

By default, `format` is set to `"github"` and `upload-sarif` is set to `"false"`, so private repositories receive inline check annotations and a Step Summary table in `$GITHUB_STEP_SUMMARY` without hitting a `403` error from GitHub Advanced Security.

## Default Usage (Private-Repo Safe)

```yaml
- uses: soundplumb/fmod-audit-action@v1
  with:
    repo: .
  env:
    SOUNDPLUMB_LICENSE_KEY: ${{ secrets.SOUNDPLUMB_LICENSE_KEY }}
```

The step runs `soundplumb scan --repo <repo> --ci --format github --summary-out <tmp>`. Inline warnings appear in the job log and the summary table is appended to `$GITHUB_STEP_SUMMARY` even when a broken reference fails the build with exit code `1`.

## Opt-In SARIF (Public Repos or GHAS Orgs)

Enable `upload-sarif` only on public repositories or inside organizations with GitHub Advanced Security Code Scanning enabled. Both `format: sarif` and `upload-sarif: "true"` are required (passing `upload-sarif: "true"` without `format: sarif` emits a warning and skips upload):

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

Do not activate new certificates inside CI workflows. Create one shared offline CI token once at [https://soundplumb.mellowdata.net/license](https://soundplumb.mellowdata.net/license) and store it as `SOUNDPLUMB_LICENSE_KEY` in your repository secrets.

## Legal Notice

SoundPlumb is an unofficial third-party tool and is not affiliated with, endorsed by, or sponsored by Firelight Technologies Pty Ltd or Unity Technologies. FMOD and FMOD Studio are trademarks of Firelight Technologies Pty Ltd. Unity is a trademark or registered trademark of Unity Technologies.
