# 🤖 gander-settings/renovate

Shareable [Renovate](https://docs.renovatebot.com/config-presets/) presets. Pick the ones you need and list them in `extends`.

📖 **Documentation:** <https://gander-settings.github.io/renovate/> · 🤖 for AI assistants: [`llms.txt`](https://gander-settings.github.io/renovate/llms.txt)

## 📦 Presets

| Preset | What it does |
| --- | --- |
| *(no name)* | `github>gander-settings/renovate` loads `default.json`: `base` plus `automerge`. Start every `extends` with it |
| `base` | Base config without automerge: `config:best-practices` (GitHub Actions and Docker images pinned to digests, weekly lock file maintenance, pinned npm `devDependencies`, 3-day release age for npm only), 3-day release age for Node.js runtime versions (`.nvmrc`, `.node-version`), semantic commits, one grouped PR per repo for patch and stable (>= 1.0) minor updates, monorepo grouping, no updates of the composer `php` requirement, no digest pins for versions in GitHub Action inputs (e.g. zizmor-action `version`), separate PRs for majors and 0.x minors, no dependency dashboard |
| `automerge` | Automerges patch updates, minor updates of stable (>= 1.0) dependencies, GitHub Actions pins and digests, Docker Hub image digests (3-day release age), pins of other dependencies, weekly lock file maintenance, plus vulnerability fixes, once every check on the branch is green or skipped (not only the required ones). Major updates are never automerged; minor updates of 0.x dependencies are not either, except the allowlisted `zizmorcore/zizmor-action` (3-day release age) |
| `forks` | Turns on `forkProcessing`, so Renovate also runs in forks |
| `pin` | Keeps a tool on one version line, e.g. PHP 7.4.x or Node 12.x. Takes 2 parameters |
| `before` | Keeps a package below a given version, e.g. TypeScript below 7. Takes 2 parameters |
| `vue` | Keeps TypeScript below 7, because `vue-tsc` does not support it yet |
| `docker` | Pins Docker image tags to digests (`docker:pinDigests`). Already part of `base` through `config:best-practices`; kept so existing configs keep working |
| `legacy` | Opens one PR per package with its newest minor, instead of one PR per minor line. Multiple majors still get separate PRs |
| `approval` | Holds every update in the Dependency Dashboard until you approve it there (`dependencyDashboardApproval`). No branches or PRs until then. Vulnerability fixes are not held |
| `disabled` | Turns Renovate off for the repo (`enabled: false`), keeping the config in place |
| `defaults` | Deprecated alias of `base`, kept so older configs keep working |

🧬 **Only `github>gander-settings/renovate` (and `base`) carry the base config.** Every other preset is a modifier: it changes a few options and does not extend the base, so the base is loaded once however many presets you list. Always start `extends` with `github>gander-settings/renovate` and list modifiers after it; a modifier on its own gives you almost nothing.

## 🚀 Quick start

Add a `renovate.json` to your repo.

🚀 **Default** (base config with automerge, the usual choice):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>gander-settings/renovate"]
}
```

🛑 **Disabled** (Renovate off, config kept; remove the second line to turn it back on):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:disabled"
  ]
}
```

🏚️ **Legacy** (project far behind on updates: one PR per package with its newest minor, instead of one per minor line):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:legacy"
  ]
}
```

Only need the base config, without automerge? Use `github>gander-settings/renovate:base` instead of `github>gander-settings/renovate`. Want updates held until you approve them? Use `github>gander-settings/renovate:approval`.

## 🍴 Working in a fork?

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:forks"
  ]
}
```

## 📌 `pin`: stay on one version line

Syntax: `pin(<dependency>,<version>)`

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:pin(php,7.4)",
    "github>gander-settings/renovate:pin(node,12)",
    "github>gander-settings/renovate:pin(npm,6)"
  ]
}
```

| Example | Allowed | Blocked |
| --- | --- | --- |
| `pin(php,7.4)` | `7.4`, `7.4.33` | `7.3.x`, `8.0.x` |
| `pin(node,12)` | `12.x.y` | `10.x`, `14.x` |
| `pin(npm,6)` | `6.x.y` | `5.x`, `7.x` |

🔄 **Upgrading?** Change the parameter, for example `pin(php,7.4)` to `pin(php,8.1)`.

## ⏳ `before`: keep a package below a version

Syntax: `before(<package>,<version>)`. Versions equal to or higher than the second parameter are skipped.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:before(typescript,7)"
  ]
}
```

| Example | Effect |
| --- | --- |
| `before(typescript,7)` | TypeScript stays on 6.x and lower |
| `before(symfony/*,5.0)` | All `symfony/*` packages stay below 5.0 |

🔓 **Ready to upgrade?** Raise the limit (`before(typescript,8)`) or remove the line.

## 💚 `vue`: Vue.js projects

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:vue"
  ]
}
```

Same as `before(typescript,7)`, with the reason built in. `vue-tsc` crashes on TypeScript 7 with `ERR_PACKAGE_PATH_NOT_EXPORTED './lib/tsc'`. Since the `vue-tsc` peer range is `>=5`, npm alone does not stop version 7, so also set `"typescript": "~6.x"` in `package.json`. Lift both together when `vue-tsc` supports TypeScript 7.

## 🐳 `docker`: pin images to digests

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:docker"
  ]
}
```

Digest updates for Docker images (a moved tag, e.g. `composer:2`) are automerged once the tag is 3 days old and CI is green, because a moved tag can change the image content. This covers Docker Hub images with a versioned tag only: unversioned tags (`latest`, `alpine`) and other registries (`ghcr.io`, `quay.io`, ECR), which publish no release timestamp, stay as PRs for review. The first pin of an image to its digest is automerged right away.

## 🏚️ `legacy`: projects far behind on updates

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:legacy"
  ]
}
```

A project many minor versions behind would otherwise get one PR per minor line (e.g. `doctrine/orm` 2.8.x, 2.9.x, … 2.20.x). `legacy` turns off `separateMultipleMinor`, so each package gets one PR with its newest minor. Majors stay separate (`separateMultipleMajor`).

## ⏸️ `approval` and `disabled`: pause a repo

Add the preset right after the default one, keep the rest of `extends` as it is:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:approval",
    "github>gander-settings/renovate:pin(php,7.4)"
  ]
}
```

- `approval`: Renovate keeps scanning and lists every pending update in the Dependency Dashboard issue (created automatically, even though `base` turns the dashboard off). Tick an update there to get its PR. Security fixes still open PRs straight away, because Renovate's `vulnerabilityAlerts` defaults set `dependencyDashboardApproval: false`.
- `disabled`: Renovate stops working on the repo. On the first run after the switch it closes its open PRs and issues and deletes its branches. Remove `disabled` from `extends` to turn it on again.

⚠️ The base config sets `enabled: true`, and later presets win. Keep `github>gander-settings/renovate` **first**: `["…:disabled", "github>gander-settings/renovate"]` turns Renovate back on.

## 🔐 Lock file maintenance

`base` refreshes the lock files once a week (`:maintainLockFilesWeekly` from `config:best-practices`, Monday before 04:00 UTC): Renovate opens one PR that updates direct and transitive dependencies within the existing constraints. The `automerge` modifier merges it once every check is green; with `base` alone it stays open for review. CI is the only gate: a repo without tests on PRs should not rely on it.

To turn it off in one repo, add `"lockFileMaintenance": {"enabled": false}`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>gander-settings/renovate"],
  "lockFileMaintenance": {
    "enabled": false
  }
}
```

## 📦 Grouped updates

`base` puts every patch update and every minor update of a stable (>= 1.0) dependency into one PR per repo, "Update all non-major dependencies" (branch `renovate/all-minor-patch`). Major updates and minor updates of 0.x dependencies keep their own PRs.

- Updates join the group as soon as they are released, except npm packages (3 days, from `config:best-practices`) and Node.js runtime versions (3 days, so Cloudflare builds can install them), and CI runs again on the updated branch.
- With `automerge`, the group is merged when every check is green. Renovate automerges a group only if every update in it is automergeable, which is why 0.x minors stay out: one of them would block the rest.
- Patch and stable minor updates of monorepos join this group too; their majors stay grouped per monorepo. GitHub Actions pins and digests are separate update types and keep their own PRs.
- ⚠️ One red update blocks the whole group. Fix the code, wait for a newer version of the failing package, or hold it back with `before` or `pin`, so the group can merge without it.

## 🧪 PR table columns (trial)

`base` sets the columns of the PR body table (`prBodyColumns`) for every update. This is a trial set, trimmed down from every column Renovate offers: keep the useful columns and delete the rest from the last `packageRules` entry in `base.json`.

| Column | Shows |
| --- | --- |
| `Package` | Package name, linked to its source |
| `Type` | Dependency type, e.g. `dependencies`, `devDependencies` |
| `Update` | Update type: `major`, `minor`, `patch`, `digest`, … |
| `Change` | Old → new version |
| `Pending` | Newer versions held back, e.g. by `minimumReleaseAge` |
| `References` | Links to the source, homepage and changelog |
| `Age` | Merge Confidence badge: how long the new version has been out |
| `Adoption` | Merge Confidence badge: share of Renovate users on the new version |
| `Passing` | Merge Confidence badge: share of updates with passing tests |
| `Confidence` | Merge Confidence badge: overall confidence for this update |

Already removed: `Current value`, `New value` and `Package file`. Add them back to `prBodyColumns` if needed.

The Merge Confidence badges only work for the `go`, `maven`, `npm`, `nuget`, `packagist`, `pypi` and `rubygems` datasources. For others (e.g. GitHub Actions, Docker) those cells stay empty or show an unknown badge.

## 🧩 Combining presets

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>gander-settings/renovate",
    "github>gander-settings/renovate:pin(php,7.4)",
    "github>gander-settings/renovate:pin(node,12)",
    "github>gander-settings/renovate:before(typescript,7)"
  ]
}
```

- 📚 Presets are merged from first to last, and later ones win when options conflict.
- ➕ `packageRules` from all presets are added together, so you can use `pin` and `before` as many times as you like.
- 🔢 Parameters are plain strings: no quotes, separated by commas. If a value contains a comma, the preset has to use `{{args}}` instead of `{{arg0}}`.

## 🧪 Validating changes

```sh
npx --yes --package renovate -- renovate-config-validator --strict --no-global *.json
```

Run it in the preset repo before pushing, because a broken preset causes a config error in every repo that extends it.

## 🗂️ Repository layout

```
default.json     ⭐ github>gander-settings/renovate: base + automerge
base.json        🧱 base config without automerge
defaults.json    🧓 deprecated alias of base
automerge.json   🚀 modifier: automerge rules
forks.json       🍴 modifier: fork processing
pin.json         📌 modifier: pin(<dependency>,<version>)
before.json      ⏳ modifier: before(<package>,<version>)
vue.json         💚 modifier: before(typescript,7)
docker.json      🐳 modifier: docker:pinDigests
legacy.json      🏚️ modifier: one PR per package for minors
approval.json    ⏸️ modifier: updates only after dashboard approval
disabled.json    🛑 modifier: Renovate turned off
docs/            📖 GitHub Pages documentation and llms.txt
```
