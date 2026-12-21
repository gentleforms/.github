<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="Gentleforms" width="340">
  </picture>
</p>

<h3 align="center">Forms only you can read.</h3>

<p align="center">
  An end-to-end encrypted form builder. Answers are encrypted in the respondent's browser, and only the form owner holds the key.
</p>

<p align="center">
  <a href="https://gentleforms.com">Website</a> ·
  <a href="https://bsky.app/profile/gentleforms.com">Bluesky</a> ·
  <a href="mailto:hello@gentleforms.com">hello@gentleforms.com</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Gentleforms interface elements: a choice question, an answer field showing only encrypted dots, a rating and a toggle" width="100%">
</picture>

<br>

## Why

Most form tools can read every answer you collect: job applications, health questions, anonymous feedback that isn't really anonymous. You can't check what happens to those answers, and a single breach makes them public.

We believe privacy should be the default, not a premium feature. Gentleforms is built so that we can't read your answers, and the code is public so you can check that claim instead of taking our word for it.

## How it works

1. **You create a form.** Questions, logic and design are stored like in any other form tool.
2. **Your browser holds the key.** When you sign in with a passkey, a key is derived on your device. It never reaches our servers.
3. **Respondents answer.** Each answer is encrypted in their browser with your form's public key before it is sent.
4. **Only you can open it.** Our servers store ciphertext. Decryption happens on your device, and nowhere else.

## What is encrypted, and what isn't

We'd rather be precise than impressive.

| Data | End-to-end encrypted | Why |
|---|---|---|
| Answers | Yes | The point of the product. |
| Questions, titles, form design | No | Respondents need to see the form before they have any key. |
| Your account email | No | We need it to send sign-in and recovery codes. |
| Billing details | No | Handled by our payment provider. |
| Response count and timestamps | No | Needed for limits, notifications and your dashboard. |

## AI agents

AI assistants can build and edit forms for you through MCP. They work with questions and settings only. Answers stay encrypted, so an agent can't read them, and neither can we.

## Account recovery

Passkeys are the only way to sign in. If you lose every device, you recover your account with a code sent to your email plus your 12-word recovery phrase. Without the phrase, nobody can decrypt your answers, including us. That is the trade-off of real end-to-end encryption, and we think it is the right one.

## Status

Gentleforms is in development and not yet publicly available. Follow along on [Bluesky](https://bsky.app/profile/gentleforms.com) to see it being built.

## Security

Found a vulnerability? Please email [hello@gentleforms.com](mailto:hello@gentleforms.com) instead of opening a public issue. We will reply within a few working days.

## License

<!-- TODO: add the license (for example AGPL-3.0) and a LICENSE file. Only call the project "open source" if it is an OSI-approved license. -->

---

<p align="center">
  Made in Germany. Hosted in Europe.
</p>
