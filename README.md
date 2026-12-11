# LangDict MCP server

Save the words and phrases from your AI chats as flashcards in [LangDict](https://mibuki.dev/langdict).

[日本語](README.ja.md)

LangDict is a flashcard app for learning languages on iPhone and Android.
It supports 17 languages, and you can study any pair of them. LangDict AI decides when each card comes back for review.

This remote MCP server lets AI assistants such as Claude, ChatGPT, Grok and Muse create LangDict decks and add cards to them.
Send "Save the words from this chat to LangDict", and the words become flashcards you can review in the app.

This repository holds documentation only. mibuki hosts the server, so there is nothing to install.

## Server

| | |
| --- | --- |
| URL | `https://langdict.api.mibuki.dev/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth. You sign in with the Google or Apple account you use in the LangDict app. |
| Official MCP Registry | [`dev.mibuki/langdict`](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.mibuki/langdict) |
| Glama | [glama.ai/mcp/connectors/dev.mibuki/langdict](https://glama.ai/mcp/connectors/dev.mibuki/langdict) |

## Tools

| Tool | What it does |
| --- | --- |
| `list_decks` | Lists your decks and their language pairs. On the free plan, it lists only decks created through AI connections. Read-only. |
| `get_quota` | Shows how many more cards AI connections can create: the total limit, the cards used, the cards left and how many one request may contain. On a plan without a card limit, it says so. Read-only. |
| `create_deck` | Creates a new deck for one language pair (source language to target language) with 1–200 cards. |
| `add_items` | Adds 1–200 cards to an existing deck, using a `deck_id` from `list_decks`. |

Each card has front text in the source language, back text in the target language, and a pronunciation for each side.
The tools can't delete or edit decks or cards.
If a request asks for more cards than you have left, nothing is saved.

The server also has two prompts: `create_deck_from_words` creates a deck from a list of words or phrases, and `add_words_to_deck` adds them to an existing deck.

## Connect

Before you start:

- Sign in to the LangDict app with Google or Apple. Guest accounts can't connect.
- On Premium, turn on cloud sync in the LangDict app first. Without it, cards can't be created.

When the LangDict sign-in page appears, sign in with the same account (Google or Apple) you use in the LangDict app, then choose "Allow".
If you sign in with a different account, the cards won't show up in your app.

### Claude

The free plan can add one custom connector. These steps use the Claude mobile app.

1. Open Claude settings and tap "Connectors".
2. Tap "+" at the top right and choose "Add custom connector".
3. Enter `LangDict` as the Name and `https://langdict.api.mibuki.dev/mcp` as the MCP server URL, then tap "Continue".
4. Leave the authentication settings as detected ("Sign in now" and "Register automatically"), scroll down and tap "Add".
5. Sign in to LangDict and tap "Allow".

Guide with screenshots: [Connect Claude](https://mibuki.dev/langdict/docs/claude)

### ChatGPT

The free plan works too. Use ChatGPT on a computer (the web version or the desktop app). The ChatGPT mobile app can't add it; on a phone, open chatgpt.com in your browser and switch to the desktop site.

1. Open ChatGPT settings and choose "Plugins" on the left.
2. Click "Browse directory", then "Add" at the top right, and choose "Add custom MCP server".
3. Enter `LangDict` as the Name. Under Connection, choose "Server URL" and enter `https://langdict.api.mibuki.dev/mcp`. Choose `OAuth` for Authentication.
4. Tick "I understand and want to continue" and click "Create as a plugin".
5. Sign in to LangDict and click "Allow".

Guide with screenshots: [Connect ChatGPT](https://mibuki.dev/langdict/docs/chatgpt)

### Grok and Muse

You don't need to open any settings. Send this message in a chat, and the assistant walks you through the connection:

```text
Connect to LangDict. URL: https://langdict.api.mibuki.dev/mcp
```

Guides: [Connect Grok](https://mibuki.dev/langdict/docs/grok) · [Connect Muse](https://mibuki.dev/langdict/docs/muse)

## Free plan limits

| | Free | Premium |
| --- | --- | --- |
| Cards created through AI connections | 40 in total | No total limit |
| Cards per request | Up to 40 | Up to 200 |

On the free plan, the AI can list and add cards to only the decks created through AI connections, not the decks you made in the app.

You can raise the free total by 40 cards for each friend you refer (up to 5 friends), and by 40 cards by answering the in-app survey once.
Details: [Get more with referrals and the survey](https://mibuki.dev/langdict/docs/referral-survey) · [Free and Premium](https://mibuki.dev/langdict/docs/plans)

## Data shared with the AI

The AI can read only your deck names and language pairs. Your cards and study history are not shared.

To disconnect, open the LangDict app, go to Settings → Connect to AI, tap the connected row, then tap "Disconnect".

## Links

- Get the app: [App Store](https://apps.apple.com/app/id6744624064) · [Google Play](https://play.google.com/store/apps/details?id=tech.mibuki.langdict)
- Website: [mibuki.dev/langdict](https://mibuki.dev/langdict)
- [Privacy Policy](https://mibuki.dev/langdict/privacy)
- [Support](https://mibuki.dev/support)

## License

The text in this repository is licensed under [CC BY 4.0](LICENSE).
