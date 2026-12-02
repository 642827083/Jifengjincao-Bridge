<p align="center">
  <img src="assets/readme-banner.webp" alt="Jifengjincao Bridge: import selected exam questions, jump between source questions and mind-map cards, and prepare AI drafts" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Noncommercial License" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/Jifengjincao-Bridge/releases/latest"><img alt="Release 1.0.5" src="https://img.shields.io/badge/release-v1.0.5-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.4.5+" src="https://img.shields.io/badge/MarginNote-4.4.5%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<h1 align="center">Jifengjincao Bridge</h1>

**Jifengjincao Bridge** is a MarginNote extension that imports past math papers and mock exams from [BBKaoyan](https://bbkaoyan.cn/) into the current study set. Select questions from a paper, a question basket, or search results, save questions with answers and explanations, and jump between the website and the matching mind-map card.

## ✨ Features

| Feature | What it does |
| --- | --- |
| **Selected questions and full papers** | Select loaded questions from a paper, the latest AI question-search results, or a question basket. You can also choose a paper in the Import tab. Cards retain their original paper and question number and are grouped by subject and paper type. |
| **Single-question import** | Enable the single-question button to insert a question as a child of the selected card or as its next sibling. |
| **Questions, images, and answers** | Preserve Markdown, LaTeX, choices, and figures. Images are saved in MarginNote for offline viewing. You can include topic tags and save answers and explanations in child cards. Reimporting skips duplicates and can add missing answers or explanations. |
| **Two-way navigation** | Open the original question from a card or locate its card from the website. The extension searches the current study set first, can search other study sets, and lets you choose from multiple matches. |
| **Card maintenance** | Repair card formatting, expand or collapse original-question comments in bulk, or enable automatic collapsing for new and repaired cards. Question content, personal notes, and handwriting are preserved. |
| **AI drafts** | Add the card's first block of text and images, saved mind-map or card handwriting, a prompt, or a combination of these to the website's AI draft. You can review and edit the draft before sending it. |

## 🚀 Installation

1. Use **MarginNote 4.4.5 or later**, enable **Allow uncertified extensions** in the extension settings, and install and enable [MN Utils](https://mnaddon.craft.me/mnapi).
2. Download the latest **.mnaddon** from [GitHub Releases](https://github.com/642827083/Jifengjincao-Bridge/releases/latest), open it in MarginNote, and follow the prompts.
3. Open the target study set and select **Jifengjincao Bridge** from the extension toolbar. Sign in on the Math tab if the website requires it.

## 🧭 Quick reference

| To do this | Use these controls |
| --- | --- |
| **Select questions or import a paper** | Choose **Import Selected Questions** beside the website's AI controls, or select a paper from the extension's **Import** tab. Review the selected questions and choose whether to include answers. |
| **Insert a question at a specific location** | In **Settings → Question Tools**, enable **Import This Question** and choose child or sibling placement. Select a mind-map card, then use the import button on the question page. |
| **Find a card from the website** | Choose **Locate Card** or **Locate Question** beside the question. In **Settings → Question Tools**, choose whether to locate or also focus the card. |
| **Return to the website from the mind map** | Select **Open Original Question** on the card. To restore the link on older cards, use **Settings → Card Tools → Repair Card Formatting**. |
| **Add material to an AI draft** | Under **Settings → AI Tools**, choose card content, a handwriting source, or a saved prompt. Select **Upload** beside the website's AI input. The extension first looks for the card that matches the question ID. In a general chat, you can use a single selected card. |

## 🔒 Data and limitations

- The extension uses the current website session. Mock exams and AI features depend on your account's website permissions. Local import records do not store passwords, cookies, or image data.
- Selecting **Upload** adds your selected material to the website draft. Images use the site's attachment flow. Each upload supports up to 5 attachments and 10 MiB of images in total. You control when the draft is sent.
- Handwriting uploads require a **MarginNote 5** version with the official media interface. Exit handwriting mode before uploading so your strokes are saved. Comment collapsing also requires support from the host app.
- The experimental **Ask AI** integration with Focus Switch opens the AI tutor for the original question from its card.

## 🛠 Development

```bash
npm ci
npm test
npm run check
npm run build
npm run build:release
```

The development build creates `Jifengjincao Bridge Test.mnaddon`. The release build creates `Jifengjincao Bridge-v<version>.mnaddon` and stops if that package already exists.

Native code lives in `src/`, web sources in `web/src/`, tests in `test/`, build and preview tools in `scripts/`, assets in `assets/`, and development and verification notes in `docs/`. The build regenerates `dist-test/`, `dist-release/`, and `src/web-dist/`. Installers and community guides are kept locally.

- [Website integration and import design](docs/bbkaoyan-to-mn-plan.md)
- [MarginNote API verification](docs/mn-api-research.md)
- [Implementation and verification notes](docs/implementation-validation.md)

## 🙏 Acknowledgments

- [mn-docs](https://mn-docs.museday.top), the community-maintained MarginNote extension API documentation.
- The MarginNote team and the [MarginNote Chinese community](https://bbs.marginnote.com.cn).

## 📄 License

[Noncommercial License](LICENSE) © 2026 [Joe233333](https://github.com/642827083).
