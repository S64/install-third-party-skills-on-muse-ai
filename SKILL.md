---
name: install-third-party-skills-on-muse-ai
description: For muse.ai only. Installs or updates third-party Agent Skills in a muse.ai environment. Clones the source repository, pins a version, and links the skill into custom-skills instead of copying files, so the installed version stays fixed and updates stay traceable. Use when a muse.ai user asks to add, install, or update a skill published in a public git repository. Does not apply to other agent products, whose skill layouts differ.
---

# Install Third-Party Skills on muse.ai

muse.ai の環境に、第三者が公開したSkillsを導入するときの手順です。このSkillはmuse.ai専用です。置き場所の `custom-skills/` と目録の `skill.yaml` はmuse.ai固有の仕組みで、他のエージェント製品にはそのまま使えません。導入元のリポジトリをcloneして正本とし、版を固定し、本体はsymlinkで参照します。コピーはしません。

分類（何が固定で、何を守り、何を決めるか）と、導入後の構造、この方法を使わない場面は、`references/method.md` にあります。判断に迷ったら参照してください。

## 始める前に決めること

着手前に、次の既定を利用者に示します。変更の希望が無い項目は、既定のまま進めます。

- upstreamの置き場所
  - 既定は `~/workspace/upstream/` です
- `skill.yaml` の文面
  - `category` の値と、`title` と `description` の文面です
  - 既定は、導入元のfrontmatterを出典にすることです
- `include_in_prompt` の扱い
  - 既定は `false` です
- 版の固定の単位
  - 既定は、tagがあればtag、無ければcommitのSHAです
- 版を上げる時の承認
  - 既定は、利用者の承認を必須にすることです
- 記録の置き場
  - 既定はありません。検証の前までに決めます
- リンクを張る付属物の範囲
  - 既定は、`SKILL.md` が参照しているものを全部つなぐことです

## 手順

### 1. 導入する前に棚卸しする

cloneの前に次を調べます。

- システムについて
  - リポジトリのclone先
    - 集約先が `~/workspace/upstream/` でよいか確認します
  - 名前の衝突
    - 同じ名前のリポジトリが `~/workspace/upstream/` に既に無いかを確認します
- 対象のリポジトリについて
  - Skillsの置き場
    - リポジトリのルート直下か、`skills/` のようなディレクトリの配下かを確認します
    - Skillsが1つだけのリポジトリと、複数が集まったリポジトリがあります
  - Skillsごとの中身
    - `SKILL.md` は必須です
    - ほかに `scripts`, `references`, `assets`, `rules` などのディレクトリや、ライセンスファイル、追加の文書が入ることがあります
    - `SKILL.md` が参照している付属物は漏れなく控えます
  - 版の固定に使えるもの
    - `releases` やtagの有無を確認します
    - tagが無いリポジトリではcommitのSHAが固定の単位に使えます
  - 実行する仕掛けの有無
    - スクリプトを含むSkillsは、導入前に中身を読みます
    - ネットワークへの送信、shellの呼び出し、認証情報へのアクセス、ファイルの削除が含まれていないかを確認します
  - 名前の衝突
    - 同じ名前のSkillsが `~/workspace/custom-skills/` に既に無いかを確認します

### 2. cloneして版を固定する

次の順に実行します。

1. リポジトリをcloneします
   - clone先は棚卸しで確認した集約先です（本書では `~/workspace/upstream/` の前提）
2. 固定する版に切り替えます
   - tagまたはcommitのSHAで指定します
3. `git status` がcleanであることを確認します

```bash
mkdir -p ~/workspace/upstream/
git clone ${リポジトリのURL} ~/workspace/upstream/${リポジトリ名}
git -C ~/workspace/upstream/${リポジトリ名}/ checkout ${tag名またはcommit SHA}
git -C ~/workspace/upstream/${リポジトリ名}/ status
```

あわせて、次の2点を守ります。

- 版の扱い
  - 固定先より新しい版が出ていても、この手順では進みません
  - 版を上げる判断は、利用者との確認を経てから、更新の手順で行います
- 正本の扱い
  - cloneしたリポジトリの中身は、この後も編集しません
  - 内容に手を入れたくなったら、まず理由を疑ってください
    - たいていは、導入する側の設定や `skill.yaml` で吸収できる話です

### 3. `skill.yaml` を書く

Skillsごとに `~/workspace/custom-skills/${Skills名}/` を作り、配下に `skill.yaml` を置きます。`category` と `include_in_prompt` は、「始める前に決めること」で決めた値を使います。

```yaml
name: "<Skills名>"
title: "<表示タイトル>"
description: "<そのSkillsが何をし、どういう場面で使うかを1文で>"
category: "Work and knowledge"
include_in_prompt: false
```

- 項目の顔ぶれ
  - `name`, `title`, `description`, `category`, `include_in_prompt` の5つです
  - この顔ぶれはプラットフォーム側で固定されていて、参照先のパスを書く項目はありません
- 書き方
  - `name`
    - ディレクトリ名と一致させます
    - 導入元では `SKILL.md` のfrontmatterの `name` とディレクトリ名が食い違う例があるため、その場合はどちらかに寄せて揃えます
  - `title` と `description`
    - `SKILL.md` のfrontmatterにある `name` と `description` を出典にして書きます
    - Agent Skillsの標準ではfrontmatterが目録を担い、muse.ai では `skill.yaml` がその役割を引き受けます
  - 5つ全部に値を入れる
    - 利用者の実測では、`title`, `category`, `include_in_prompt` が無い `skill.yaml` は、一覧に `description` が載らず、Skillsが選ばれにくくなります
  - `include_in_prompt`
    - 毎回の会話に載せたいSkillsだけ `true` にします
    - 通常は `false` にし、必要なときにSkills検索で見つかる状態にします

### 4. 本体をリンクでつなぐ

`SKILL.md` と、棚卸しで確認した付属物を、リンクでつなぎます。

```bash
U=~/workspace/upstream/${リポジトリ名}/${Skillsの置き場}
C=~/workspace/custom-skills

# 原則は、`SKILL.md` が参照している付属物を全部つなぐことです
ln -s $U/${Skills名}/SKILL.md $C/${Skills名}/SKILL.md

# 以降は例です。リポジトリに無いものへのリンクは作りません
# 付属物の顔ぶれはSkillsごとに違うため、本書ではファイル名の固定リストは作りません
ln -s $U/${Skills名}/references $C/${Skills名}/references
ln -s $U/${Skills名}/scripts $C/${Skills名}/scripts
```

### 5. 検証する

導入が終わったら、次を全部確認します。確認は新しいセッションで行います。

- Skillsの確認
  - [ ] Skills検索で、導入したSkillsがヒットする（新しいセッションで確認する）
- リンクの確認
  - [ ] 各 `SKILL.md` がリンク越しに読める
  - [ ] 壊れたリンクが無い（`find ~/workspace/custom-skills/ -xtype l` の結果が空）
- upstreamの確認
  - [ ] `git status` がcleanのままである
- 記録の確認
  - [ ] 固定した版の値が、自分の記録に残っている

## 版を上げるとき

この手順は、承認を必須とする運用で書いています。承認を必須にするかどうか自体は「始める前に決めること」です。自動で上げる運用を採る場合は、2と3をその運用に合わせて読み替えてください。

1. 現在の固定先と新しい版を比べます
   - `git -C ~/workspace/upstream/${リポジトリ名}/ fetch --tags` を実行します
2. 差分を確認し、利用者へ報告して承認を得ます
   - 承認なしに固定先は動かしません
3. 承認後に固定先を新しい版へ動かします
   - リンクはそのまま追随します
4. 検証の項目をもう一度確認します
   - 新版でSkillsや付属物が増えていたら、その分を追加します

## うまくいかないとき

- Skills検索にヒットしない
  - まず新しいセッションで確認してください
  - それでも出ない場合は、 `skill.yaml` の5項目が全部そろっているか、`name` がディレクトリ名と一致しているかを見ます
- `SKILL.md` が読めない
  - リンク切れの可能性があります
  - `find ~/workspace/custom-skills/ -xtype l` で壊れたリンクを調べ、リンク先のパスが棚卸しの記録と合っているかを確認します
- upstreamの `git status` がcleanでない
  - 固定した正本の中で編集が起きています
  - 変更を正本へ残すのではなく、導入する側の設定で吸収できないかを先に検討してください
- 導入したのに会話へ反映されない
  - Skillsはセッションの開始時に読み込まれるため、反映は次のセッションからです
  - `include_in_prompt` を `true` にしたSkillsも同じです
