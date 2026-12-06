# 方法の分類と構造

このSkillはmuse.ai専用です。他のエージェント製品のSkills配置とは仕組みが違います。

`install-third-party-skills-on-muse-ai` の手順が前提にしている分類と、導入後の構造、この方法を使わない場面をまとめています。手順そのものは SKILL.md にあります。

## 固定されていること、守ること、決められること

手順の記述は3種類に分かれます。種類を取り違えると、変えられる部分を律儀に守って窮屈になったり、変えてはいけない部分を変えて仕組みを壊したりします。

| 種類 | 意味 | 例 |
| --- | --- | --- |
| 固定 | プラットフォームと仕様の決まりで、導入方法によらず変えられない | 置き場所、`skill.yaml` の項目、`name` とディレクトリ名の一致 |
| 守ること | この方法を選んだ場合の決めで、破ると前提が崩れる | 版の固定、upstreamの無編集、リンクでの参照 |
| 決めること | どちらでも成立するので、導入する側が先に決める | upstreamの置き場所、`category` の値、承認の要否 |

### プラットフォーム側で固定されていること

- 置き場所
  - Skillsの置き場所は `~/workspace/custom-skills/${Skills名}/` で、`skill.yaml` は `SKILL.md` の隣に置きます
- `skill.yaml` の項目
  - `name`, `title`, `description`, `category`, `include_in_prompt` の5つです
  - 参照先のパスを書く項目はありません
- `name` とディレクトリ名の一致
  - `skill.yaml` の `name` はディレクトリ名と一致させます
- Skillsの本体
  - 本体は `SKILL.md` で、frontmatterに `name` と `description` が要ります
- 読み込まれるタイミング
  - Skillsはセッションの開始時に読み込まれます
  - 導入した直後のセッションには反映されません

### この手法で守ること

次は、この方法を選んだ場合の決めです。破ると、この方法の前提である「版が固定され、更新を追跡できる」状態が崩れます。

- 正本の置き方
  - 正本はgitリポジトリそのものにします
  - zip配布やインストーラーが置いたファイルは正本にしません
- 版の固定
  - 版を固定し、固定先を手続きなしに動かさない
- upstreamの無編集
  - upstreamの中身を編集しません
  - 自分のファイルもupstreamの中には置きません
- 参照の仕方
  - 本体と付属物はコピーでなくリンクで参照します
  - リンクはファイル単位で張ります
    - ディレクトリごとリンクすると `skill.yaml` の置き場がupstreamの中になり、1つ前の決めとぶつかります
- 他の製品向けの仕掛け
  - plugin、hook、インストーラー、MCPサーバーは製品ごとに別物です。持ち込みません
  - muse.ai で動くのは、原則として文章で書かれた `SKILL.md` と、その付属文書です

この節の外にもう1つ、方法を問わず守ることがあります。スクリプトを含むSkillsは、導入前に中身を読むことです。これは安全のための確認で、手法の好みの話ではありません。

## 導入後の構造

- `~/workspace/upstream/${リポジトリ名}/`
  - 導入元のリポジトリをcloneしたもの
  - そのまま正本にする
  - tagまたはcommitで版を固定し、中身は編集しない
- `~/workspace/custom-skills/${Skills名}/skill.yaml`
  - 導入する側が書く目録ファイル
  - 自分で管理するファイルはこれだけ
- `~/workspace/custom-skills/${Skills名}/SKILL.md`
  - upstreamの `SKILL.md` へのsymlink
- `~/workspace/custom-skills/${Skills名}/${付属物}`
  - `SKILL.md` が参照する付属物へのsymlink
  - 必要なものだけを張る

この形では、版を上げる作業はupstreamの固定先を動かすことと同義になります。リンク先が新しい版を指すため、`custom-skills/` 側のファイルを作り直す必要はありません。

## この方法を使わない場面

導入の方法はこの1つだけではありません。インストーラーで配置する方法、コピーした上でlockfileやhashで版を管理する方法もあり、それぞれ成立する条件が違います。この方法は、版の固定と追跡を一番確実に保てる形として選んだものです。次の場面では、この方法をそのまま使わず、場面に合う方法を選びます。

- pluginでしか配布されていないSkills
  - リポジトリの中にSkillsのディレクトリの実体があれば、そのディレクトリだけを対象にこの手順を使えます
  - 実体が無ければ導入を見送ります
- 実行の仕掛けが本体になっているSkills
  - MCPサーバーやhookのようなSkillsが該当します
  - 文章の部分はこの手順で導入できますが、仕掛けの接続は別の作業です
    - 安全性の確認と利用者の承認が要ります
- zipやパッケージでしか配布されていないSkills
  - gitリポジトリがあれば、そちらを正本にします
  - 写しでしか手に入らない場合は、入手元の版とファイルのhashを記録し、更新を追跡できない例外として利用者に明示します
- 単一ファイルで配布されているSkills
  - ディレクトリを作り、`SKILL.md` として置いて `skill.yaml` を添えます
  - 本文は写しになるため、版とhashの記録をあわせて行います

## 根拠

この手順は、次の公開資料と実測に基づきます。

- Agent Skillsの仕様（`SKILL.md` の形式とfrontmatterの規定）
  - https://agentskills.io/specification
- muse.ai のカスタムスキルの置き場所と、`SKILL.md` と `skill.yaml` の2ファイル構成についての利用者の実践記事
  - https://note.com/fishing_cat/n/nddb25c0e505b
- `skill.yaml` の項目が不足するとSkillsが選ばれにくくなるという実測の報告
  - https://museagent.news/help/skill-yaml-routing-fields/
- 第三者Skillsを導入する前に、版の固定とhashの確認、スクリプトの点検を行うという実践の報告
  - https://museagent.news/help/vet-a-skill-before-installing/
- Skillsの固定と復元をlockfileで扱うCLIの実装（版固定の考え方の出典）
  - https://github.com/vercel-labs/skills
- コピーしたSkillsが追跡されずに古くなる問題を扱った実践記事
  - https://dev.to/louis_esterhuizen_8aa8bb8/your-agent-is-probably-running-stale-skills-18pe
