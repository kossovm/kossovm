<picture><source media="(prefers-color-scheme: light)" srcset="img/board-light.svg"><img src="img/board-dark.svg" alt="Maksim Kossov" width="100%"></picture>

I study Computer Science in the 2+2 programme of Satbayev University and City University of Hong Kong. I'm from Aktobe, Kazakhstan. I build software, machine learning models and hardware, usually for places I know from the inside: a coffee shop, a school lab, the student house I live in.

[aqy.kz](https://aqy.kz) · [Telegram](https://t.me/kossovm) · [LinkedIn](https://linkedin.com/in/kossovm) · [Email](mailto:kossovm@outlook.com) · [Русский](README.ru.md)

## Running now

<p>
<a href="https://aqy.kz"><picture><source media="(prefers-color-scheme: light)" srcset="img/site-light.svg"><img src="img/site-dark.svg" alt="aqy.kz" width="160"></picture></a>
<a href="https://qb.aqy.kz"><picture><source media="(prefers-color-scheme: light)" srcset="img/qb-light.svg"><img src="img/qb-dark.svg" alt="Question Bank" width="160"></picture></a>
<a href="https://dorm.kz"><picture><source media="(prefers-color-scheme: light)" srcset="img/dorm-light.svg"><img src="img/dorm-dark.svg" alt="dorm.kz" width="160"></picture></a>
<a href="https://dorm.kz/404"><picture><source media="(prefers-color-scheme: light)" srcset="img/room404-light.svg"><img src="img/room404-dark.svg" alt="Room 404" width="160"></picture></a>
<a href="https://aqy.kz/tezjol"><picture><source media="(prefers-color-scheme: light)" srcset="img/tezjol-light.svg"><img src="img/tezjol-dark.svg" alt="Tezjol" width="160"></picture></a>
</p>

Tezjol is a first-semester web project, a site for a made-up scooter rental. The rest are described below.

## Private code

These repositories are private, so here is what's inside.

### AqyChat

An AI agent on WhatsApp for student houses in Almaty. It answers in Russian, Kazakh and English, finds available beds, works out bus routes, files requests and hands disputes to staff. It comes with a web panel for setting the bot up and testing it.

- What the bot is allowed to do is decided by code, not by the model. The model asks for an action, and the code answers yes, no or "a person decides".
- Replies wait in a database queue. A restart doesn't lose them, and a new message cancels an answer that is already out of date.
- A prompt change that fixes one thing tends to break another, so I keep 103 reference conversations and check tool calls, language and forbidden phrases against them.
- Voice messages in Kazakh and Russian are transcribed on one CPU core, no GPU. Word error rate is 8–9% on 20 clips per language from FLEURS, a public speech dataset.

<sub>Python, FastAPI, Claude API, WhatsApp Cloud API, React, TypeScript</sub>

### dorm.kz

The system that runs a network of student houses: move-ins, bills, deposits, cleaning rota, utilities, accounting and inventory, in three languages. The [front page](https://dorm.kz) shows which beds are available right now.

- The cleaning rota is built by pure functions: same input, same result. Real life is harder: someone leaves, or there are more areas to clean than people. A second pass handles those cases and also looks at who cleaned last time.
- Money is stored in whole tenge, the Kazakh currency, with double-entry bookkeeping. Bills and payments can't be deleted, even with a direct database query. They can only be reversed.
- 5 roles and 141 actions live in one permission table. The tests include deliberately broken versions of it and must fail on them.

<sub>TypeScript, Next.js, PostgreSQL, Drizzle, Playwright, Docker</sub>

### Room 404

The [404 page of dorm.kz](https://dorm.kz/404) is my room in a student house, drawn in pixels. There is a cat, a music player, day and night, four seasons and a quest with four endings. One mode shows the real time and weather in Almaty.

- No game engine: TypeScript and Canvas 2D. Light is calculated for every pixel, so the window and the desk lamp light the room like real sources.
- A test walks through the quest states and proves that from any of them you can reach an ending or start over.

<sub>TypeScript, Canvas 2D, Web Audio</sub>

### Question Bank

[SAT and NUET practice](https://qb.aqy.kz) for Turan school (NUET is the Nazarbayev University entrance test): question search, timed practice and mock exams where the second module depends on how you did in the first. If the page closes mid-test, open it again in the same browser and you are back at the same question.

<sub>JavaScript without a framework, KaTeX, Desmos</sub>

### AqyPOS

A point-of-sale system for coffee shops. Finalist at nFactorial Incubator 2026. Coffee shops paid $700 for it in two months. [Watch the pitch](https://www.youtube.com/live/uZsEcgugEkk?si=HRDfIjXyWDRBzsy4&t=9840).

- FIFO inventory with weighted-average costing, double-entry accounting covered by 230 tests, separate modes for waiters and the kitchen.
- PAX A930RTX payment terminals use an undocumented protocol, so I reverse-engineered it.

<sub>FastAPI, PostgreSQL, Redis, Next.js, Docker, iiko Cloud API</sub>

## Public code

- [**aqy.kz**](https://github.com/kossovm/aqy.kz). Short links, text sharing, QR codes, PNG to SVG and 14 PDF tools. Files are processed in a container with no network.
- [**Holdline**](https://github.com/kossovm/Holdline). A trainer for conversations about money: asking for a raise, discussing an offer, agreeing on rent. Ordinary code decides how the conversation goes. The language model labels what you say, words the replies and comments on the round, but is not allowed to state any numbers. Built by a team of three for Business Cup 2.0, I was the captain.
- [**ReqVal**](https://github.com/kossovm/Perplexity-ai-requirements-validator). An AI agent that reads a requirements document before development starts and asks its owner about contradictions. Every quote the model gives is checked against the document by code. Team project, BCC-HUB × MNU FinTech hackathon.

## Hardware and machine learning

**AqyLab.** An IoT lab station: a custom ESP32-S3 board, 18 sensors, 3D-printed cases. Tested in 7 schools. Silver at INFOMATRIX ASIA 2026.

**DisasterVision.** Team project. GRU networks forecast floods from time series, autoencoders work on wildfires from satellite images, GANs simulate how water spreads. The field sensors harvest their own power. Gold at INFOMATRIX ASIA 2025.

**Vending machine.** New software for an 8-slot machine that came with no documentation: an Android kiosk on its own screen, an order server and QR payments. Before turning the motor, the machine logs that it is about to. If the power dies halfway, it reports "result unknown" instead of dispensing twice.

**Aqbobek Technopark.** I founded the technology lab: 4 engineering zones and a hardware course for 150+ students a week.

<sub>I write AqyChat, dorm.kz, Room 404, aqy.kz, Holdline, ReqVal and the vending software together with Claude Code.</sub>
