# dev-toolkit

[English](#english) | [日本語](#日本語)

## English

Opinionated shell scripts to bootstrap, secure, and audit personal GitHub repositories.

### Features

- **`new-repo.sh`** — Create a new repo with layered templates (common + stack overlay) and GitHub security settings, all in one command
- **`secure-repo.sh`** — Idempotently apply security settings (secret scanning, push protection, branch protection, etc.) to any existing repo
- **`audit-repos.sh`** — Audit your repos for security and configuration compliance (public and/or private, owned or shared with you)
- **`skills/`** — [Claude Code](https://code.claude.com/docs/en/skills) skills that work in any repository

### Requirements

- **bash** (macOS / Linux / WSL2 — not compatible with Windows cmd or PowerShell)
- [GitHub CLI (`gh`)](https://cli.github.com/) — authenticated via `gh auth login`
- **git**

### Quick Start

```bash
git clone https://github.com/yh-catalysis/dev-toolkit.git
cd dev-toolkit

# Create a new Python project (private by default)
./bin/new-repo.sh my-tool --stack python

# Create a public JS/TS project
./bin/new-repo.sh my-app --stack js --public --license mit

# Apply security settings to an existing repo
./bin/secure-repo.sh owner/repo-name

# Audit every repo you own (public and private)
./bin/audit-repos.sh
```

### What `new-repo.sh` creates

| Where | What happens |
| --- | --- |
| Local directory | `~/projects/github/personal/<repo-name>`. Change the parent directory with `--clone-dir` or `DEV_TOOLKIT_CLONE_DIR`. An argument that contains `/` or starts with `.` is used as the path itself |
| GitHub | Creates `<your-account>/<repo-name>` if it does not exist (private unless you pass `--public`), sets its SSH URL as `origin`, runs `secure-repo.sh`, and turns off Wiki and Projects. The owner is always the account `gh` is logged in to, so the script cannot create a repo under an organization |
| Commits | None. The GitHub repo stays empty until you push. `POST_SETUP.md` lists the steps |

You can run the same command again: existing files are left as they are, and only what is missing is added.

### Choosing a license

`new-repo.sh` never picks a license for you. Once someone has a copy under an open source license, you cannot take that permission back, so choose one with `--license`.

| Value | What is added |
| --- | --- |
| `mit` | MIT License |
| `apache-2.0` | Apache License 2.0 |
| `all-rights-reserved` | A notice that no permission is granted |
| `none` | Nothing |

- Without `--license`, a private repo gets no license file, and a public one stops before anything is created
- An existing license file is never changed
- The Python template declares the same license in `pyproject.toml`, or leaves the field out if there is none to declare

If you change the license when you make a private repo public, the old license stays in the Git history. To publish without it, start the public repo from a fresh history.

### Choosing which repos `audit-repos.sh` checks

With no options, `audit-repos.sh` checks every repository you own, both public and private, except archived ones. These options change that:

| Option | Values | Default | What it means |
| --- | --- | --- | --- |
| `--visibility` | `all`, `public`, `private` | `all` | Include public repos, private repos, or both |
| `--affiliation` | `owner`, `collaborator`, `organization_member` (comma-separated), or `all` | `owner` | Your relationship to the repo (GitHub calls this "affiliation") |
| `--include-archived` | — | off | Also check archived repos. They are skipped by default: archived repos are read-only, so their warnings cannot be acted on |

The `--affiliation` values:

- `owner` — repos under your own account
- `collaborator` — someone else's repos that you were invited to
- `organization_member` — repos of an organization you belong to

```bash
# Only your public repos (same as --visibility public)
./bin/audit-repos.sh --public-only

# Private repos you own or were invited to
./bin/audit-repos.sh --visibility private --affiliation owner,collaborator

# Every repo you can access
./bin/audit-repos.sh --affiliation all
```

Some checks need admin access to the repo: Dependabot alerts, Dependabot security updates, and the security features of public repos. GitHub hides these settings from people who are not admins, so on such repos (usually `collaborator` and `organization_member` ones) these checks are shown as "not checked" instead of as warnings.

`--user <username>` audits another account instead of yours. GitHub lists only the public repos that account owns, so `--user` cannot be combined with `--visibility private` / `all` or with an `--affiliation` other than `owner`.

### Template Structure

```text
templates/
├── common/          # Shared across all repos (SECURITY.md, renovate.json, CLAUDE.md, etc.)
├── licenses/        # Licenses to choose from with --license
├── python/          # Python overlay (pyproject.toml, .python-version, CI, smoke test, etc.)
├── js/              # JS/TS overlay (.node-version, CI, etc.)
└── dotnet/          # .NET overlay (global.json, CI, etc.)
```

Placeholders in templates are replaced automatically:

| Placeholder | Replaced with |
| --- | --- |
| `{{PROJECT_NAME}}` | Repository name |
| `{{YEAR}}` | Current year |
| `{{GITHUB_USER}}` | GitHub username |

### Claude Code Skills

`skills/` holds [Claude Code skills](https://code.claude.com/docs/en/skills) that work in any repository. Link a skill into your personal skills folder to use it in all your projects on that machine. Pulling this repo updates the skill.

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/renovate-triage" ~/.claude/skills/renovate-triage
ln -s "$PWD/skills/renovate-sweep" ~/.claude/skills/renovate-sweep
```

| Skill | What it does | Where to start Claude Code |
| --- | --- | --- |
| `renovate-triage` | Matches open Dependabot alerts to Renovate PRs, puts the PRs in merge order, and reports which ones are ready and what needs your decision | Inside the repository |
| `renovate-sweep` | Goes through every repository that uses Renovate, merges the PRs that meet its conditions one by one, and reports the rest with reasons. Say "report only" to skip the merges. It follows `renovate-triage`, so link both | The directory that holds your clones, outside any repository, so that a `gh` command without `-R` fails instead of touching the wrong repository |

Personal skills don't load in Cowork or cloud sessions.

### Design Decisions

- **No auto-commit or auto-push** — The script creates the GitHub repo, but your files stay local: it writes them and generates a `POST_SETUP.md` checklist. You decide when to commit and push.
- **All GitHub Actions pinned by commit SHA** — Prevents tag-based supply chain attacks (e.g., force-push tag hijacking).
- **Layered templates over GitHub Template Repos** — One set of common files + per-stack overlays, easier to maintain than N template repos.
- **Renovate for dependency updates, Dependabot for alerts only** — Running both opens duplicate PRs. Dependabot alerts stay on because Renovate's `vulnerabilityAlerts` reads them to open security PRs; `dependabot.yml` and Dependabot security updates are not used.
- **Exact versions in each ecosystem's standard file, bumped by Renovate** — Templates pin Node.js in `.node-version`, Python in `.python-version`, and the .NET SDK in `global.json`, and CI reads these files instead of repeating the version in workflows. The files are not tied to any one version manager, and Renovate opens the update PRs. A range such as `24` does not move to new patches on its own either; it only lets local and CI end up on different ones. `mise.toml` is only for tools that have no standard file (e.g. Terraform).
- **Templates show what you would pick for a new repo today** — Runtimes stay on the newest supported release (the newest LTS where there is one), so a new repo starts with as much support left as possible. Renovate keeps moving them here and in generated repos, because neither `renovate.json` caps a version. Add a cap only when you have a reason to stay behind.

### License

[MIT](LICENSE)

---

## 日本語

個人 GitHub リポジトリの作成・セキュリティ設定・監査を標準化するシェルスクリプト集です。

### 機能

- **`new-repo.sh`** — レイヤード テンプレート（共通 + スタック別オーバーレイ）の適用と GitHub セキュリティ設定をワンコマンドで実行
- **`secure-repo.sh`** — 既存リポジトリにセキュリティ設定を冪等に適用（secret scanning, push protection, ブランチ保護など）
- **`audit-repos.sh`** — リポジトリのセキュリティ・設定準拠状態を監査（公開・非公開や、自分の所有か招待されたものかを選べる）
- **`skills/`** — どのリポジトリでも使える [Claude Code](https://code.claude.com/docs/en/skills) の skill

### 動作要件

- **bash**（macOS / Linux / WSL2。Windows cmd や PowerShell では動作しません）
- [GitHub CLI (`gh`)](https://cli.github.com/)（`gh auth login` で認証済みであること）
- **git**

### クイックスタート

```bash
git clone https://github.com/yh-catalysis/dev-toolkit.git
cd dev-toolkit

# Python プロジェクト（デフォルトはプライベート）
./bin/new-repo.sh my-tool --stack python

# JS/TS プロジェクト（パブリック）
./bin/new-repo.sh my-app --stack js --public --license mit

# 既存リポジトリにセキュリティ設定を適用
./bin/secure-repo.sh owner/repo-name

# 自分が所有するリポジトリを、公開・非公開とも監査
./bin/audit-repos.sh
```

### `new-repo.sh` が作るもの

| 場所 | 動作 |
| --- | --- |
| ローカルのディレクトリ | `~/projects/github/personal/<リポジトリ名>`。親ディレクトリは `--clone-dir` か環境変数 `DEV_TOOLKIT_CLONE_DIR` で変えられる。引数に `/` を含むか `.` で始まるときは、そのパスをそのまま使う |
| GitHub | `<自分のアカウント>/<リポジトリ名>` が無ければ作る（`--public` を付けなければ非公開）。`origin` に SSH の URL を設定し、`secure-repo.sh` を実行して、Wiki と Projects を無効にする。所有者は常に `gh` でログイン中のアカウントで、Organization の下には作れない |
| コミット | しない。プッシュするまで GitHub のリポジトリは空のまま。手順は `POST_SETUP.md` に書かれる |

同じコマンドは再度実行できる。既存のファイルはそのままで、足りないものだけを追加する。

### ライセンスの選び方

`new-repo.sh` が、ライセンスを勝手に決めることはありません。オープンソースのライセンスで一度渡したコードの許諾は取り消せないので、`--license` で選びます。

| 値 | 入るもの |
| --- | --- |
| `mit` | MIT License |
| `apache-2.0` | Apache License 2.0 |
| `all-rights-reserved` | 利用を許諾しないことの表示 |
| `none` | 何も入れない |

- `--license` を付けないと、非公開ならライセンスのファイルを入れず、公開なら何も作らずに止まる
- 既にあるライセンスのファイルは変えない
- Python のテンプレートは、`pyproject.toml` にも同じライセンスを書く。書くものが無ければ項目ごと省く

非公開のリポジトリを公開するときにライセンスを変えても、前のライセンスは Git の履歴に残ります。残したくなければ、履歴を新しくして公開用のリポジトリを作ります。

### `audit-repos.sh` の監査対象の選び方

オプションを付けないと、自分が所有するリポジトリを、公開・非公開の区別なくすべて監査します（アーカイブ済みは除く）。対象は次のオプションで変えられます。

| オプション | 値 | 既定 | 意味 |
| --- | --- | --- | --- |
| `--visibility` | `all` / `public` / `private` | `all` | 公開リポジトリと非公開リポジトリのどちらを含めるか |
| `--affiliation` | `owner` / `collaborator` / `organization_member`（カンマ区切り）、または `all` | `owner` | 自分とリポジトリの関係（GitHub の用語で affiliation） |
| `--include-archived` | — | 付けない | アーカイブ済みのリポジトリも監査する。アーカイブ済みは読み取り専用で、警告が出ても直せないので、既定では飛ばす |

`--affiliation` の値の意味:

- `owner` — 自分のアカウントにあるリポジトリ
- `collaborator` — 他人のリポジトリのうち、自分が招待されたもの
- `organization_member` — 自分が所属する Organization のリポジトリ

```bash
# 公開リポジトリだけ（--visibility public と同じ）
./bin/audit-repos.sh --public-only

# 自分が所有する、または招待された非公開リポジトリ
./bin/audit-repos.sh --visibility private --affiliation owner,collaborator

# アクセスできるリポジトリすべて
./bin/audit-repos.sh --affiliation all
```

一部の確認には、リポジトリの admin 権限が要ります（Dependabot alerts、Dependabot security updates、公開リポジトリのセキュリティ機能）。GitHub はこれらの設定を admin 以外には見せません。そのため admin でないリポジトリ（多くは `collaborator` と `organization_member` のもの）では、警告にせず「not checked」と表示します。

`--user <ユーザー名>` を付けると、自分ではなく別のアカウントを監査します。GitHub が返すのはそのアカウントが所有する公開リポジトリだけなので、`--user` は `--visibility private` / `all` や、`owner` 以外の `--affiliation` とは一緒に使えません。

### テンプレート構成

```text
templates/
├── common/          # 全リポ共通（SECURITY.md, renovate.json, CLAUDE.md 等）
├── licenses/        # --license で選ぶライセンス
├── python/          # Python 用オーバーレイ（pyproject.toml, .python-version, CI, スモークテスト等）
├── js/              # JS/TS 用オーバーレイ（.node-version, CI 等）
└── dotnet/          # .NET 用オーバーレイ（global.json, CI 等）
```

テンプレート内のプレースホルダは自動置換されます:

| プレースホルダ | 置換内容 |
| --- | --- |
| `{{PROJECT_NAME}}` | リポジトリ名 |
| `{{YEAR}}` | 作成年 |
| `{{GITHUB_USER}}` | GitHub ユーザー名 |

### Claude Code の skill

`skills/` には、どのリポジトリでも使える [Claude Code の skill](https://code.claude.com/docs/en/skills) を置いています。個人の skill のフォルダにリンクを張ると、そのマシンの全プロジェクトで使えます。このリポジトリを pull すれば skill も更新されます。

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD/skills/renovate-triage" ~/.claude/skills/renovate-triage
ln -s "$PWD/skills/renovate-sweep" ~/.claude/skills/renovate-sweep
```

| skill | できること | Claude Code を起動する場所 |
| --- | --- | --- |
| `renovate-triage` | 開いている Dependabot alerts を Renovate の PR と突き合わせ、マージの順番と、マージできる状態か、判断が要るものを報告する | そのリポジトリの中 |
| `renovate-sweep` | Renovate を使っているリポジトリを横断し、条件を満たす PR を1本ずつマージして、残りを理由つきで報告する。「報告だけ」と頼めばマージしない。`renovate-triage` の手順に従うので、両方のリンクを張る | クローンをまとめた親ディレクトリ。リポジトリの外なら、`-R` を忘れた `gh` が失敗するので、別のリポジトリを操作せずに済む |

個人の skill は、Cowork やクラウドのセッションでは読み込まれません。

### 設計方針

- **自動コミット・プッシュをしない** — GitHub のリポジトリは作るが、ファイルはローカルに置き、`POST_SETUP.md` チェックリストを生成するところまで。コミットとプッシュのタイミングはユーザーが決める。
- **全 GitHub Actions をコミット SHA で固定** — タグの force-push によるサプライチェーン攻撃を防止。
- **GitHub Template Repos ではなくレイヤードテンプレート** — 共通テンプレート + スタック別オーバーレイの構成で、N 個のテンプレートリポジトリを管理するより保守が容易。
- **依存更新は Renovate、Dependabot はアラートだけ** — 両方で更新すると PR が二重に出る。Renovate の `vulnerabilityAlerts` は Dependabot alerts を読んで脆弱性の PR を作るので、alerts は有効のままにする。`dependabot.yml` と Dependabot security updates は使わない。
- **版は各エコシステム標準のファイルで完全固定し、Renovate が上げる** — テンプレートは Node.js を `.node-version`、Python を `.python-version`、.NET SDK を `global.json` で固定し、CI はワークフローに版を書かずにこれらのファイルを読む。特定のバージョン管理ツールに縛られず、更新の PR は Renovate が出す。`24` のような範囲指定にしても、新しいパッチに勝手に上がるわけではなく、手元と CI で版がずれるだけ。`mise.toml` は標準のファイルが無いツール（Terraform など）にだけ使う。
- **テンプレートは「今新しく作るならこれ」を保つ** — ランタイムは最新のサポート版（LTS があるものは最新の LTS）を使い、新しいリポジトリができるだけ長いサポート期間で始まるようにする。どちらの `renovate.json` にも版の上限が無いので、ここでも生成したリポジトリでも Renovate が上げ続ける。上限は、古い版に留まる理由があるときだけ書く。

### ライセンス

[MIT](LICENSE)
