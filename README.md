# Agents

Claude Code・Codex・Grok Build・Hermes などの AI コーディングエージェントを、1 つの窓でまとめて使うための macOS アプリです。

- エンジンごとのセッションを左のサイドバーに並べ、切り替えながら使えます
- ファイルの変更・承認・ターミナル・内部ブラウザを、会話と同じ画面で扱えます
- worktree での並行作業や、子のセッション（ワーカー）への作業の分担ができます

このリポジトリには、配布物（アプリ）だけを置いています。ソースコードは公開していません。

## ダウンロードと入れ方

1. [最新の版](https://github.com/branch10480/agents-releases/releases/latest) の「Assets」から `Agents-<番号>-arm64.dmg` を落とします
2. dmg を開き、`Agents` を `Applications` へドラッグします
3. `アプリケーション` フォルダから Agents を開きます

アプリは Apple の Developer ID で署名し、Apple の公証（notarization）を受けています。

## 動く環境

- Apple Silicon の Mac（M1 以降）
- macOS 14 以上
- 使うエンジンの CLI を、各自でインストールしてログインしておくこと
  - 例: Claude Code（`claude`）、Codex（`codex`）
  - アプリは CLI を `~/.local/bin` → `/opt/homebrew/bin` → `/usr/local/bin` の順に探します
  - 各サービスの利用料・利用規約は、それぞれのサービスのものに従います

## アップデート

アプリが、起動の 1 分後と 6 時間ごとに、このリポジトリの新しい版を確かめます。新しい版があると、サイドバーの歯車の左の更新アイコンが青くなります。押すと、落として署名を確かめ、入れ替えて起動し直します。設定やセッションはそのまま残ります。

新しく入れた Mac では、何もしていないとき（実行中の作業が無く、10 分以上操作していないとき）に、確認なしで入れ替えます。メニューの［Agents］→［この Mac で、何もしていないときに自動でアップデート］で切り替えられます。

## 落とした物を確かめる

入れた後に、署名と公証を確かめられます。

```sh
codesign --verify --deep --strict -R='anchor apple generic and identifier "com.github.branch10480.agents" and certificate leaf[subject.OU] = "67NJZVUMG3" and certificate leaf = H"EE30026E278DFF5874ED5034DC9F55C07F757CB6"' /Applications/Agents.app
spctl -a -vv -t exec /Applications/Agents.app
```

`spctl` の結果に `source=Notarized Developer ID` と出れば、Apple の公証を受けた版です。

## 利用条件

無償で使えます。再配布はご遠慮ください（紹介はこのページへのリンクでお願いします）。アプリは現状のまま提供し、保証はしません。詳しくは [利用条件（TERMS.md）](TERMS.md) をご覧ください。

Claude Code・Codex などのエージェントは、各自でインストールしてログインし、それぞれの提供元の規約に従って使ってください。Agents は各サービスの提供元とは関係がなく、資格情報を集めたり、利用料を代わりに払ったりしません。

同梱しているオープンソースのソフトウェアの表記は、アプリの中の `Agents.app/Contents/Resources/licenses/` にあります（次の版から、Rust と npm の部品の一覧も入ります）。

## 不具合の報告

[Issues](https://github.com/branch10480/agents-releases/issues) へお願いします。報告には、アプリの版（［新着情報］か `アプリケーション` の情報で確認できます）と、macOS の版を書いてください。ログやスクリーンショットには、鍵・トークン・個人の情報が写っていないことを確かめてから添えてください。
