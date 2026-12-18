# DeepSeek Harness RTL

Right-to-left text support for the [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) Web UI. Persian, Arabic and Hebrew messages align and read correctly, including lines that mix RTL text with English words, file names and code.

[![License: MIT](https://img.shields.io/github/license/Farzin-CS/DeepSeek-Harness-RTL)](LICENSE)
[![Release](https://img.shields.io/github/v/tag/Farzin-CS/DeepSeek-Harness-RTL?label=release)](https://github.com/Farzin-CS/DeepSeek-Harness-RTL/tags)

![The same Persian message without and with the bundle](test/compare.png)

Left: the Harness today. Persian lines are left-aligned, list markers and quote bars sit on the left, and mixed lines read out of order. Right: the same message with this bundle installed.

The bundle is a stylesheet and a small DOM observer for the browser side of the `desktop`/Web profile. It has no build step, no dependencies and no Host services.

## Why it is needed

The Harness shell is written left to right. No stylesheet sets `direction` and no element has a `dir` attribute, so every message inherits a left-to-right paragraph level. Persian text then shows:

- lines packed to the left,
- list markers and quote bars on the wrong side, sometimes over the text,
- sentence-final punctuation at the wrong end,
- mixed Persian and English lines in the wrong order.

## What it changes

| Part | Behaviour |
| --- | --- |
| Paragraph direction | Each paragraph, list item, heading, quote and table cell picks its own base direction with the first-strong rule of UAX #9. RTL and LTR paragraphs can sit in one message. |
| Alignment | Each block aligns to its own direction, not the inherited one. |
| Mixed lines | A block that starts with an English term but is mostly Persian, such as `` - `useState`: وضعیت کامپوننت ``, is set to RTL by a majority rule. |
| Code | `pre`, `code`, `kbd`, `samp` and code-block headers are forced LTR and isolated, so commands and paths inside a Persian sentence keep their order. |
| Lists and quotes | Indents, quote bars and task checkboxes use `inline-start` and `inline-end`, so RTL lists keep their markers on the right. |
| Composer | Plain inputs and text areas get `dir="auto"`. The Lexical editor already sets it on its editable roots. |

Only the transcript and Markdown areas change (`[data-chat-flow]`, `[class*="_markdown_"]`). Sidebars, settings and the rest of the shell stay left to right.

## Installation

In a Harness profile, open the Plugin Manager and install with this spec:

```
github:Farzin-CS/DeepSeek-Harness-RTL
```

To pin a release:

```
github:Farzin-CS/DeepSeek-Harness-RTL#v1.0.1
```

To install from a local copy, clone the repository and install the folder path:

```bash
git clone https://github.com/Farzin-CS/DeepSeek-Harness-RTL.git
```

The bundle adds one Loader row, `rtl-bidi`, after the profile's other bundles. Reload the page once after installing. To turn it off, disable or remove it in **Settings > Plugins**.

## Limitations

- Direction is chosen per block. An English sentence that contains one Persian word stays left to right.
- Markdown tables keep left-to-right column order. Text inside each cell is aligned on its own.
- The bundle does not ship or select a Persian font. The browser's fallback font draws Arabic-script letters.
- A block that holds only digits or punctuation keeps the direction around it.

## Development

`client.js` is a prebuilt browser module in the platform's `window.__ModuleLoader__.load({ id, factory })` format. There is no compile step: edit the file and reload the page. A locally linked install picks up the change directly.

The stylesheet is a template string near the top of `client.js`. Its order matters: prose rules, then code rules, then the pinned-direction rule that overrides the majority rule.

### Checking the rendering

`test/fixture.html` copies the transcript DOM and the Harness Markdown CSS. `test/compare.html` shows both states side by side. With a Chromium-based browser:

```bash
msedge --headless=new --allow-file-access-from-files --hide-scrollbars \
  --window-size=620,1600 --virtual-time-budget=6000 \
  --screenshot=test/after.png \
  "file:///<repo>/test/fixture.html?plugin=1"
```

`--dump-dom` on the same URL shows the result: `data-dsh-dir="rtl"` on Persian blocks, `data-dsh-dir="ltr"` on English blocks, and no attribute on blocks with only digits or punctuation.

## License

MIT. See [LICENSE](LICENSE).
