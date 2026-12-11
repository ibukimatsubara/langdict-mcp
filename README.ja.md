# LangDict MCP サーバー

AI とのチャットに出てきた単語や表現を、[LangDict](https://mibuki.dev/ja/langdict) の単語カードとして保存できます。

[English](README.md)

LangDict は、iPhone と Android で使う語学学習の単語帳アプリです。
17言語に対応し、どの2言語の組み合わせでも学べます。復習のタイミングは LangDict AI が決めます。

このリモートの MCP サーバーを使うと、Claude・ChatGPT・Grok・Muse などの AI が、LangDict のデッキを作ったり、カードを足したりできます。
「今の会話で出てきた単語を LangDict に保存して」と送ると、その単語がカードになり、アプリで復習できます。

このリポジトリには説明だけを置いています。サーバーは mibuki が運用しているので、インストールするものはありません。

## サーバー

| | |
| --- | --- |
| URL | `https://langdict.api.mibuki.dev/mcp` |
| 通信方式 | Streamable HTTP |
| 認証 | OAuth。LangDict アプリで使っている Google か Apple のアカウントでログインします。 |
| 公式 MCP Registry | [`dev.mibuki/langdict`](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.mibuki/langdict) |
| Glama | [glama.ai/mcp/connectors/dev.mibuki/langdict](https://glama.ai/mcp/connectors/dev.mibuki/langdict) |

## ツール

| ツール | できること |
| --- | --- |
| `list_decks` | デッキの一覧と、それぞれの言語の組み合わせを返します。無料プランでは、AI 連携で作ったデッキだけが出ます。読み取りだけです。 |
| `get_quota` | AI 連携であと何枚カードを作れるかを返します（合計の上限、使った枚数、残りの枚数、1回の依頼で送れる枚数）。上限のないプランでは、上限がないことを返します。読み取りだけです。 |
| `create_deck` | 1つの言語の組み合わせ（学ぶ元の言語から学ぶ言語）で新しいデッキを作り、カードを1〜200枚入れます。 |
| `add_items` | `list_decks` で得た `deck_id` を使い、今あるデッキにカードを1〜200枚足します。 |

カードには、表（元の言語）と裏（学ぶ言語）の文と、それぞれの発音が入ります。
これらのツールでは、デッキやカードの削除・編集はできません。
残りの枚数より多いカードを頼むと、1枚も保存されません。

ツールのほかに、プロンプトが2つあります。`create_deck_from_words` は単語や表現の一覧から新しいデッキを作り、`add_words_to_deck` は今あるデッキに足します。

## つなぎ方

始める前に、次を済ませておきます。

- LangDict アプリに Google か Apple でログインする。ゲストのままでは連携できません。
- Premium の場合は、先に LangDict アプリでクラウド同期をつなぐ。つないでいないと、カードを作れません。

LangDict のログイン画面が出たら、LangDict アプリと同じアカウント（Google か Apple）でログインし、「許可する」を押します。
違うアカウントでログインすると、作ったカードがアプリに表示されません。

### Claude

無料プランでも、カスタムコネクタを1つ追加できます。スマホの Claude アプリ（英語表示）での手順です。

1. Claude の設定を開き、「Connectors」を押す。
2. 右上の「+」を押し、「Add custom connector」を選ぶ。
3. Name に `LangDict`、MCP server URL に `https://langdict.api.mibuki.dev/mcp` を入れ、「Continue」を押す。
4. 認証の設定（「Sign in now」と「Register automatically」）は自動で選ばれているので、そのまま画面の下までスクロールし、「Add」を押す。
5. LangDict にログインし、「許可する」を押す。

画像つきの手順: [Claude と連携](https://mibuki.dev/ja/langdict/docs/claude)

### ChatGPT

無料プランでも連携できます。PC の ChatGPT（Web 版かデスクトップアプリ）を使います。スマホの ChatGPT アプリからは追加できません。スマホでは、ブラウザで chatgpt.com を開き、「PC版サイトを表示」に切り替えます。

1. ChatGPT の設定を開き、左の「Plugins」（日本語表示では「プラグイン」）を選ぶ。
2. 右上の「Browse directory」を押し、開いた画面の右上の「Add」から「Add custom MCP server」を選ぶ。
3. Name に `LangDict` を入れる。Connection で「Server URL」を選んで `https://langdict.api.mibuki.dev/mcp` を入れ、Authentication は `OAuth` を選ぶ。
4. 「I understand and want to continue」にチェックを入れ、「Create as a plugin」を押す。
5. LangDict にログインし、「許可する」を押す。

画像つきの手順: [ChatGPT と連携](https://mibuki.dev/ja/langdict/docs/chatgpt)

### Grok と Muse

設定画面を開く必要はありません。チャットで次のように送ると、接続が進みます。

```text
LangDict につないで。URL: https://langdict.api.mibuki.dev/mcp
```

手順: [Grok と連携](https://mibuki.dev/ja/langdict/docs/grok) · [Muse と連携](https://mibuki.dev/ja/langdict/docs/muse)

## 無料プランの上限

| | 無料 | Premium |
| --- | --- | --- |
| AI 連携で作れるカード | 合計40枚まで | 合計の上限なし |
| 1回の依頼で作れるカード | 40枚まで | 200枚まで |

無料プランで、AI が一覧を見てカードを足せるのは、AI 連携で作ったデッキだけです。アプリで作ったデッキには足せません。

無料プランの合計は、友達を紹介すると1人につき40枚（5人まで）、アプリ内のアンケートに1回答えると40枚増えます。
詳しくは [紹介とアンケートで枠を増やす](https://mibuki.dev/ja/langdict/docs/referral-survey) と [無料と Premium](https://mibuki.dev/ja/langdict/docs/plans) を見てください。

## AI に渡るデータ

AI が読めるのは、デッキの名前と言語の組み合わせだけです。カードの中身と学習履歴は渡りません。

連携を解除するときは、LangDict アプリの「設定」→「AIと連携」で連携済みの行を押し、「解除する」を押します。

## リンク

- アプリ: [App Store](https://apps.apple.com/jp/app/id6744624064) · [Google Play](https://play.google.com/store/apps/details?id=tech.mibuki.langdict)
- サイト: [mibuki.dev/ja/langdict](https://mibuki.dev/ja/langdict)
- [プライバシーポリシー](https://mibuki.dev/ja/langdict/privacy)
- [サポート](https://mibuki.dev/ja/support)

## ライセンス

このリポジトリの文章は [CC BY 4.0](LICENSE) で公開しています。
