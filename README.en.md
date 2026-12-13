# Which time is right? · Check your notices with GPT-6.3 Astra

[![Which time is right? Spot the mistake before you send the notice](guia/assets/banner-en.jpg)](https://inematds.github.io/astra63-produtividade/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A short example for anyone who sends notices about classes, events, or appointments and worries about getting the time or link wrong. It uses three notices for a fictional workshop, including the official page, an international invitation, and a reminder. Try to spot the mistakes in your browser, then compare your answer with what GPT-6.3 Astra, OpenAI’s AI, found in the same notices. Then copy the ready-to-use prompt to check your own notices. All you need for the challenge is a browser. To check your own notices, use the AI you already use.

## 📖 User guide

Full guide **https://inematds.github.io/astra63-produtividade/guia/en/**

Try the challenge in your browser at https://inematds.github.io/astra63-produtividade/kit/

<!-- VIDEO: astra63-produtividade -->

## Start by pasting this prompt into your AI

```text
I want to check whether my announcements for the same event say the same thing. Don’t send, publish, or change anything. Just point out any issues.

1. First, ask for the text of the official announcement, including the date, time, city or time zone, and link. Wait for my reply.
2. Then ask for the other announcements, one at a time. Remind me to remove names and phone numbers.
3. If an announcement leaves out the time zone, ask me. Don’t guess.
4. Convert all times to the official announcement’s time zone and show how you worked them out. Check whether the date changes, too.
5. Make a table with columns for the announcement, its excerpt, the excerpt from the official announcement, what’s wrong, and the smallest fix.
6. Make a second list of details that look different but are correct, such as 16:00 UTC and 13:00 Brasília time. Explain why.
7. Finish by saying what you couldn’t check, such as whether the link opens the right page.
Use plain language.
```

## Limits

- The workshop is fictional, and the example uses just three short notices.
- Astra answered each of two prompts once, the test prompt and the ready-to-use prompt above. We didn’t measure response time.
- The prompt compares text. You still need to open the link and send the message yourself.

---

## Setup

You’ll need a browser. To run the kit locally, you’ll also need `git` and Python 3. No API key is required.

```sh
git clone https://github.com/inematds/astra63-produtividade.git
cd astra63-produtividade
python3 -m http.server 8091 --bind 127.0.0.1
```

Open http://127.0.0.1:8091/kit/

| File | What it is |
|---|---|
| `kit/index.html` | the challenge with three notices, four checkboxes, and an explanation |
| `kit/oficina.txt` | the unedited GPT-6.3 Astra response to the first prompt |
| `kit/pedido-pronto.txt` | the ready-to-use prompt above with all three notices and the unedited response |
| `guia/` | this explanation in three languages |

The kit is in Portuguese. To test it, select only “Horário do lembrete” and “Link do lembrete” and click “Conferir”. You should see “Acertou. Os dois erros estão no lembrete.”

## The process from start to finish

1. 🧠 Write the three notices and decide which one is official · `kit/index.html`
2. 🤖 Ask Astra to check the notices · response in `kit/oficina.txt`
3. ⚙️ Check the reader’s selections using the same time zone calculation · “Conferir” button
4. 🤖 Check your own notices with your AI · prompt above
5. 🧠 Read the flagged excerpts, fix the mistakes, and open the link before sending

Build it from scratch with the [PLAYBOOK](PLAYBOOK.en.md) · Learn about the model in the [OpenAI announcement](https://openai.com/index/introducing-gpt-6-3-astra/)
