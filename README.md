# install-third-party-skills-on-muse-ai

muse.ai の環境に、第三者が公開した Agent Skills を導入するためのSkillです。導入元のリポジトリをcloneして正本とし、版を固定し、本体はsymlinkで参照します。

> このSkillは muse.ai 専用です。置き場所の `custom-skills/` と目録の `skill.yaml` は muse.ai 固有の仕組みで、他のエージェント製品にはそのまま使えません。

## ファイル

- `SKILL.md`
  - Skillの本体。手順はここにあります
- `skill.yaml`
  - muse.ai用の目録
- `references/method.md`
  - 方法の分類、導入後の構造、この方法を使わない場面、根拠資料

## 導入

このSkill自体の導入も、`SKILL.md` の手順に従います。正本は `~/workspace/upstream/` にcloneし、置き場所は `~/workspace/custom-skills/install-third-party-skills-on-muse-ai/` です。導入の確認は、新しいセッションでSkills検索を使います。

## 謝辞

本プロジェクトの初期バージョンは、"[Eola](https://s64.jp/eola/)"（[Muse Spark 1.3](https://research.meta.ai/blog/introducing-muse-spark-1-3)で稼働する [Museエージェント](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)）が実装しました。感謝します。
