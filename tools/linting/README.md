# Linting

**Automated enforcement of the repo's content conventions.** Three independent checkers cover different failure classes. Run all three before opening a PR.

Parent: [tools/](../) · Rules they enforce: [CLAUDE.md](../../CLAUDE.md)

## The three checkers

| Checker | Catches | Needs installing |
|---|---|---|
| `check_playbook.py` | Broken relative links, malformed LaTeX delimiters | No. Python 3, no dependencies. |
| `check_frontmatter.py` | Missing/invalid YAML frontmatter, version drift between Constitution and root README | No. Python 3, no dependencies. |
| Vale + the `TCG` style | Banned vocabulary, emojis, punctuation density, retired terms | Yes. See below. |

### check_frontmatter.py

Validates the YAML frontmatter block on every document in `theory/`, `practice/` and `context/`. No dependencies.

It checks six things:

| Check | Why it exists |
|---|---|
| `title` matches the H1 | So a generated index cannot drift from the page it indexes. |
| `layer` matches the directory | Catches a file moved between groups without its metadata following. |
| `status` is one of active, under-review, superseded | `under-review` marks a rule or test still in force whose replacement is being argued. |
| `operationalizes` names real axioms | Makes the theory-to-practice trace machine-readable. |
| `canonical_source` resolves | A dead pointer to a canonical home is worse than none. |
| Constitution version equals the root README footer | Ensures both move together on every canonical change. |

### check_playbook.py

Walks every `.md` file outside `.git`, `.claude`, `node_modules`, and `.gemini`. Reports two error classes and exits non-zero if either fires.

```bash
python3 tools/linting/check_playbook.py
```

1. **LaTeX integrity.** Unclosed inline or block math delimiters, and delimiters nested inside each other. Currency amounts and template placeholders are not treated as opening a math block.
2. **Link validity.** Every relative link resolves to a file that exists. Web URLs, `mailto:`, and `#` anchors are skipped.

> [!NOTE]
> The script scans raw text and does not skip fenced code blocks. A math delimiter or a relative link inside an example will be validated as though it were real. Describe such examples in prose, or point them at a path that actually resolves from the file you are editing.

### Vale

```bash
brew install vale
vale .
```

Configuration lives in [`.vale.ini`](../../.vale.ini) at the repo root, which points `StylesPath` here and applies the `TCG` style to all `*.md`. `MinAlertLevel` is `warning`, so warnings surface alongside errors.

## The TCG style rules

| Rule | Level | Enforces |
|---|---|---|
<!-- vale TCG.AntiHype = NO -->
| [`AntiHype.yml`](./styles/TCG/AntiHype.yml) | error | The banned-word list (*synergy*, *revolutionize*, *disruptive*, *cutting-edge*, *seamlessly*, *unlock potential*). Case-insensitive. |
| [`NoEmoji.yml`](./styles/TCG/NoEmoji.yml) | error | No emoji anywhere, across nine Unicode ranges including the variation selector. |
| [`Punctuation.yml`](./styles/TCG/Punctuation.yml) | warning | At most 3 em dashes plus semicolons combined (short-form prose). |
| [`PunctuationReference.yml`](./styles/TCG/PunctuationReference.yml) | warning | At most 30, for reference and operational material. The repo-wide default. |
| [`RetiredTerms.yml`](./styles/TCG/RetiredTerms.yml) | error | Vocabulary and file paths the framework has replaced. Reports the current term to use. |
<!-- vale TCG.AntiHype = YES -->

### Adding a retired term

Whenever you rename an axiom, instrument, or file path, add a row to `swap:` in [`RetiredTerms.yml`](./styles/TCG/RetiredTerms.yml) **in the same commit as the rename**.

<!-- vale TCG.RetiredTerms = NO -->
```yaml
swap:
  Law of Friction: Law of Future Cost
```
<!-- vale TCG.RetiredTerms = YES -->

Keys are regexes and the match is case-sensitive. The `message` template fills `%s` with the retired term and then the replacement.

### Naming a retired term on purpose

Where a file must quote a retired term or banned word to document it, fence the passage:

```markdown
<!-- vale TCG.RetiredTerms = NO -->
Renamed from the previous axiom name.
<!-- vale TCG.RetiredTerms = YES -->
```

The same form works for any rule in the table, for example `<!-- vale TCG.AntiHype = NO -->`.

## Pre-commit hook

A ready-to-use pre-commit hook is provided in [`.githooks/pre-commit`](../../.githooks/pre-commit). It runs `check_playbook.py`, `check_frontmatter.py`, and `vale .` automatically before every commit.

To activate it for your local clone:

```bash
git config core.hooksPath .githooks
```

## Known limitations

- **None of the checkers validates claims against the Constitution.** They catch stale vocabulary and broken links, not stale reasoning. A description can use every current term and still describe a superseded claim. That still needs a human reading both files side by side.
- **`PunctuationReference.yml` counts per file, not per section.** Restructure into periods rather than raising the limit.

