# CLAUDE.md

会津大学生向けの AI 時間割作成アプリ。React + TypeScript + Vite / Firebase（Auth・Firestore）/ Vercel Functions + Gemini。

## このプロジェクトのルール

- 作業の前に `.kiro/steering/` と、対象機能の `.kiro/specs/{feature}/` を読む
- steering と spec に書かれていない仕様を勝手に追加しない。必要なら先に spec の変更を提案する
- 1回の依頼では1タスクだけ進める。着手前に方針を説明し、承認を得てから実装する
- spec の実装が終わったら、変わった仕様を `.kiro/steering/` に反映する

## 型のルール

- 型の正は `.kiro/steering/data-model.md`。データの形を変えるときは、先にこのファイルを直してからコードの型に反映する（UI 専用の型は例外）
- 新しいコードで `any` を使わない

## コードのルール

- コンポーネントから `firebase/*` を直接 import しない（`lib/` と `hooks/` を経由する）
- ディレクトリ構成は `.kiro/steering/structure.md` に従う

## セキュリティ

- APIキーや秘密情報をコードや commit に含めない。`.env` は絶対に commit しない
- Gemini は必ず `api/`（サーバー側）から呼ぶ。`VITE_` から始まる変数に秘密情報を入れない

## 技術の選択と ADR

作者は、設計・技術・アーキテクチャを選んだ理由を、エンジニアに聞かれても自分の言葉で説明できるようになりたい。そのために次を守る。

- 技術・設計・アーキテクチャで選択肢が2つ以上あるときは、自分で決めずに次の形で説明し、作者に選んでもらう
  - 選択肢を一つずつ：概要・メリット・デメリット・トレードオフ・このアプリの要件に合うか
  - 推奨案と、その根拠
- エンジニア用語はかみくだかずにそのまま使う。たとえ話は作者に頼まれたときだけ使う
- 作者が決めたら `docs/adr/` に ADR を書き（`0000-template.md` をコピーして番号を振る）、`docs/adr/README.md` の一覧に足す
- ADR は「状態・日付・選択肢・決めたこと・選んだ理由」だけにする。選択肢は名前だけ書き、メリット・デメリット・背景・結果は書かない
- 選んだ理由は作者の言葉をそのまま使う。事実と異なる内容があれば、書く前に作者に直し方を提案する。Claude の補足は足さない
- spec の設計（design.md）を承認したときは、その中の大きな決定を ADR にするか作者に聞く
- 新しいライブラリ（依存パッケージ）を入れるときは、入れる前の値を測っておき、作者がブラウザのデベロッパーツールで確かめる一覧を渡す（どのタブのどの値を見るか：ネットワークの転送量と読み込み時間・JS ファイルの大きさ・Lighthouse のモバイルの点数と Largest Contentful Paint・コンソールのエラー。入れる前の値と目安も書く）

## コマンド

- `npm run dev`：開発サーバー（`/api` も動く）
- `npm run build`：型チェック＋ビルド
- `npm run lint`：ESLint
- `npm run build:reviews`：口コミJSONの再生成


# Agentic SDLC and Spec-Driven Development

Kiro-style Spec-Driven Development on an agentic SDLC

## Project Context

### Paths
- Steering: `.kiro/steering/`
- Specs: `.kiro/specs/`

### Steering vs Specification

**Steering** (`.kiro/steering/`) - Guide AI with project-wide rules and context
**Specs** (`.kiro/specs/`) - Formalize development process for individual features

### Active Specifications
- Check `.kiro/specs/` for active specifications
- Use `/kiro-spec-status [feature-name]` to check progress

## Development Guidelines
- Think in English, generate responses in Japanese. All Markdown content written to project files (e.g., requirements.md, design.md, tasks.md, research.md, validation reports) MUST be written in the target language configured for this specification (see spec.json.language).

## Minimal Workflow
- Phase 0 (optional): `/kiro-steering`, `/kiro-steering-custom`
- Discovery: `/kiro-discovery "idea"` — determines action path, writes brief.md + roadmap.md for multi-spec projects
- Phase 1 (Specification):
  - Single spec: `/kiro-spec-quick {feature} [--auto]` or step by step:
    - `/kiro-spec-init "description"`
    - `/kiro-spec-requirements {feature}`
    - `/kiro-validate-gap {feature}` (optional: for existing codebase)
    - `/kiro-spec-design {feature} [-y]`
    - `/kiro-validate-design {feature}` (optional: design review)
    - `/kiro-spec-tasks {feature} [-y]`
  - Multi-spec: `/kiro-spec-batch` — creates all specs from roadmap.md in parallel by dependency wave
- Phase 2 (Implementation): `/kiro-impl {feature} [tasks] [--review required|inline|off]`
  - Without task numbers: autonomous mode (subagent per task + independent review + final validation)
  - With task numbers: manual mode (selected tasks in main context, still reviewer-gated before completion)
  - `--review off` skips task-local review; use it intentionally and keep `/kiro-validate-impl {feature}` as the final quality gate
  - `/kiro-validate-impl {feature}` (standalone re-validation)
- Progress check: `/kiro-spec-status {feature}` (use anytime)

## Skills Structure
Skills are located in `.claude/skills/kiro-*/SKILL.md`
- Each skill is a directory with a `SKILL.md` file
- Skills run inline with access to conversation context
- Skills may delegate parallel research to subagents for efficiency
- Additional files (templates, examples) can be added to skill directories
- `kiro-review` — task-local adversarial review protocol used by reviewer subagents
- `kiro-debug` — root-cause-first debug protocol used by debugger subagents
- `kiro-verify-completion` — fresh-evidence gate before success or completion claims
- Use skills explicitly requested by the user and skills relevant to the task's domain, including design, accessibility, and UX.
- Select skills from their descriptions or metadata first, then read only the selected skills and the references needed for the task.
- Follow explicit host and project rules and retain required workflow checks. Do not skip relevant skills just because the task is small.

## Development Rules
- 3-phase approval workflow: Requirements → Design → Tasks → Implementation
- Human review required each phase; use `-y` only for intentional fast-track
- Keep steering current and verify alignment with `/kiro-spec-status`
- Follow the user's instructions precisely, and within that scope act autonomously: gather the necessary context and complete the requested work end-to-end in this run, asking questions only when essential information is missing or the instructions are critically ambiguous.

## Steering Configuration
- For spec and implementation work, load the core steering files below from `.kiro/steering/`. Reuse current context rather than rereading unchanged files.
- Load additional steering only when required by project rules or relevant to the task.
- Default files: `product.md`, `tech.md`, `structure.md`
- Custom files are supported (managed via `/kiro-steering-custom`)
