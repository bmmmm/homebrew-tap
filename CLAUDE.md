# homebrew-tap

Homebrew Tap für bmmmm-Formulae. Aktuell eine Formula: `claudii`.

## Identity

Commits authored as `bmmmm <hi@brtsz.de>`, pushed to Forgejo via HTTPS-with-token.
See `~/ops/runbooks/identity-setup.md`.

## Conventions

- Cross-repo notes, runbooks, audits: `~/ops/`

## Install (User-Side)

```bash
brew tap bmmmm/tap
brew install claudii
```

## Formula

| Datei | Beschreibung |
|-------|-------------|
| `Formula/claudii.rb` | claudii — zsh plugin + CLI for Claude Code power users |

## Update-Workflow (bei neuem claudii Release)

**Nicht manuell editieren.** URL + SHA in `claudii.rb` werden automatisch von
`scripts/release.sh` im claudii-Repo aktualisiert (single source of truth liegt dort).

Formula-Caveats (Install-Hinweise) ebenfalls nur in `Formula/claudii.rb` ändern —
nicht in claudii/CLAUDE.md, die verweist nur hierher.

## Testing

```bash
brew audit --strict Formula/claudii.rb
brew install --build-from-source Formula/claudii.rb
```
