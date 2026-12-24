<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gentleforms/.github/main/profile/assets/header-dark.png">
  <img src="https://raw.githubusercontent.com/gentleforms/.github/main/profile/assets/header-light.png" alt="Gentleforms: Forms only you can read." width="100%">
</picture>

## What is Gentleforms

Gentleforms is an end-to-end encrypted form builder. You build a form, share a link, and read the answers. Every answer is encrypted in the respondent's browser, and only the team that owns the form holds the key. Proudly developed in Germany, hosted in Europe.

> [!NOTE]
> Gentleforms is in early development and not available yet. Everything below describes how we intend it to work, not a finished product. Follow along on [Bluesky](https://bsky.app/profile/gentleforms.com).

## Why

Most form tools can read every answer you collect: client intake, health questions, anonymous feedback that isn't really anonymous. You can't check what happens to those answers, and a single breach makes them public.

We genuinely believe privacy should be the default, not a premium feature. So we are building Gentleforms in a way that we can't read your answers, and in the open, so you can check that claim instead of taking our word for it.

## How it is supposed to work

1. **You create a form.** Questions, logic and design are stored like in any other form tool.
2. **Your device holds the key.** When you sign in, your browser will derive a key from your password. Neither the password nor this key is ever meant to reach our servers.
3. **Respondents answer.** Each answer will be encrypted in their browser with your team's public key before it is sent.
4. **Only you can open it.** Our servers will only ever store ciphertext. Decryption happens on your device, and nowhere else.

## Target architecture

- **Encryption in the browser.** Each team gets its own key pair. The public key ships with the team's forms. Every member gets their own encrypted copy of the private key, which only their account key can open.
- **A password that stays in your browser.** You choose your own, with at least 15 characters. Your browser derives two things from it: a proof that lets you sign in, and the account key that unlocks your answers. We only ever get the proof.
- **A code at every sign-in.** It comes by email or from an authenticator app.
- **Recovery without a back door.** If you forget your password, you get back in with a code sent to your email plus the 12 words on your emergency sheet, which you save when you sign up. We don't have these words, so we can't open your answers for you if they are lost too.
- **AI agents without access to answers.** Assistants can build and edit forms through MCP. They work with questions and settings only, never with answers.
- **Hosted in the EU.** Application, database and storage run in European data centres.

### What will be encrypted, and what won't

We'd rather be precise than impressive.

| Data | End-to-end encrypted | Why |
|---|---|---|
| Answers | Yes | The point of the product. |
| Questions, titles, form design | No | Respondents need to see the form before they have any key. |
| Your account email | No | We need it to send sign-in and recovery codes. |
| Billing details | No | Handled by our payment provider. |
| Response count and timestamps | No | Needed for limits, notifications and your dashboard. |

## Our domains

These three domains belong to us. None of them serves a website yet.

| Domain | What it will be used for |
|---|---|
| `gentleforms.com` | Our main domain: website, app and email |
| `gentleforms.eu` | Forms only. Every form you get a link to will live here |
| `gentleforms.de` | Redirects to `gentleforms.com` |

> [!WARNING]
> Any other domain isn't ours, even if it looks like it or says it belongs to us. Watch out for typos, such as a missing "s" or a different ending. If we ever add a domain, it will be listed here first. We don't plan to add any beyond these three.

You will only ever sign in on `gentleforms.com`, never on a form. If you come across a site that pretends to be us, please tell us at [security@gentleforms.com](mailto:security@gentleforms.com).

## Security and contributing

Found a vulnerability? Please email [security@gentleforms.com](mailto:security@gentleforms.com) instead of opening a public issue.

Read our [security policy](https://github.com/gentleforms/.github/blob/main/SECURITY.md) for what to include and how we handle reports. Want to contribute? See [CONTRIBUTING.md](https://github.com/gentleforms/.github/blob/main/CONTRIBUTING.md) and our [Code of Conduct](https://github.com/gentleforms/.github/blob/main/CODE_OF_CONDUCT.md).

## Contact

- **Bluesky:** [@gentleforms.com](https://bsky.app/profile/gentleforms.com), where we build in public
- **Email:** [hello@gentleforms.com](mailto:hello@gentleforms.com)

## License

There is no product code yet. Once there is, it will be public. Each repository has its own license, so check the `LICENSE` file in the repository you are looking at.

The Gentleforms name, logo and brand assets are not covered by those licenses.
