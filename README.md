# install-third-party-skills-on-muse-ai

muse.ai の環境に、第三者が公開した Agent Skills を導入するためのSkillです。導入元のリポジトリをcloneして正本とし、版を固定し、本体はsymlinkで参照します。

> このSkillは muse.ai 専用です。置き場所の `custom-skills/` と目録の `skill.yaml` は muse.ai 固有の仕組みで、他のエージェント製品にはそのまま使えません。

## ファイル

- `SKILL.md`
  - Skillの本体。手順はここにあります
- `skill.yaml`
  - muse.ai用の目録
- `references/method.md`
  - 方法の分類、導入後の構造、検査の各段が担う範囲、この方法を使わない場面、限界、根拠資料
- `references/scanner.md`
  - scannerの取得と実行の詳細
- `references/repository-trust.md`
  - 配布元の信頼性評価の詳細
- `references/inspection-report.md`
  - 検査報告の様式

## 導入

このSkill自体の導入も、`SKILL.md` の手順に従います。承認を得たcloneを `~/workspace/upstream/` に移し、置き場所は `~/workspace/custom-skills/install-third-party-skills-on-muse-ai/` です。導入の確認は、新しいセッションでSkills検索を使います。

## 謝辞

本プロジェクトの初期バージョンは、"[Eola](https://s64.jp/eola/)"（[Muse Spark 1.3](https://research.meta.ai/blog/introducing-muse-spark-1-3)で稼働する [Museエージェント](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)）が実装しました。感謝します。

v2.0.0の原案は、"[Eola](https://s64.jp/eola/)"（[Muse Wonder 1.0](https://research.meta.ai/blog/muse-wonder)で稼働する [Museエージェント](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)）が作成し、レビューと修正は [GPT-6.2 Astra](https://openai.com/index/introducing-gpt-6-2-astra-sol/) および [GPT-6.2 Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/) を併用した [OpenAI Codex](https://openai.com/codex/) が行いました。両エージェントに感謝します。
