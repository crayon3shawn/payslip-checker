# 🇦🇺 AU Payslip Checker

> Check your Australian payslip in minutes. Log your shifts, pick your award, and see what you should have been paid.

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)
[![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white)](https://vitest.dev/)

<img width="100%" alt="AU Payslip Checker preview" src="https://github.com/user-attachments/assets/45cba4d5-e82e-44df-ac43-57322f1de7f1" />

---

## The problem

Underpayment is common in Australia. It hits casuals, hospitality and retail staff, and working-holiday makers hardest. Pay rules live in Modern Awards and Enterprise Agreements full of overtime tiers, weekend penalties, minimum engagements and break rules. Most workers can't check their payslip by hand, so mistakes go unnoticed.

**AU Payslip Checker** turns those rules into a simple calculator. You enter the hours you worked and the app shows a line-by-line estimate of what you should have been paid. Compare it with your payslip and you'll know whether something is off.

## Key features

- **Award-aware calculations**: choose from 40+ Fair Work Modern Awards (plus an example Enterprise Agreement). Each award has its own penalty rates, overtime tiers and break rules.
- **Shift-by-shift logging**: add weekday, Saturday, Sunday and public-holiday shifts and get a weekly breakdown.
- **Overtime and penalty engine**: handles daily and weekly ordinary-hours limits, tiered overtime (e.g. 1.5x then 2x), weekend and public-holiday rates, and minimum-payment guarantees.
- **Casual and permanent modes**: works out casual loading correctly, so overtime and penalties use the base rate.
- **Superannuation estimate**: shows the employer super that should be paid on top of your wages.
- **Award reference pages**: a plain-language summary of each award's rules.
- **Privacy-first**: everything runs in your browser. Your data is saved only in `localStorage`. There's no backend, no account and no tracking.
- **Bilingual UI**: English and Traditional Chinese.

## Tech stack

| Layer     | Choice                                     |
| --------- | ------------------------------------------ |
| UI        | React 19 + TypeScript                      |
| Build     | Vite                                       |
| Testing   | Vitest (unit tests for calculator & award data) |
| Linting   | ESLint + typescript-eslint                 |
| Storage   | Browser `localStorage` (no server)         |

## Getting started

**Prerequisites:** Node.js 20

```bash
git clone https://github.com/crayon3shawn/payslip-checker.git
cd payslip-checker
npm install
npm run dev        # start the dev server at http://localhost:5173
```

Other scripts:

```bash
npm test           # run the unit tests (Vitest)
npm run lint       # lint the codebase
npm run build      # type-check and build for production into dist/
npm run preview    # serve the production build locally
```

## Project structure

```text
src/
├── components/        # UI: main view, award selector, award detail page, modals
├── data/awards.ts     # Award definitions: rates, OT tiers, penalties, break rules
├── hooks/usePayslip.ts# State management + localStorage persistence
├── utils/calculator.ts# Core pay calculation engine
├── utils/formatters.ts
└── locales/           # en / zh-TW translations
```

To add or adjust an award, edit `src/data/awards.ts`. The calculator reads its rules from there.

## How calculations work (default rules)

- **Ordinary hours**: 38 per week. The daily limit is `38 / days worked`, so 7.6 h for a 5-day week.
- **Weekday overtime**: the first 3 hours at 1.5x, then 2x.
- **Saturday**: the first 3 hours at 1.5x, then 2x.
- **Sunday**: 2x, with a 4-hour minimum payment.
- **Public holidays**: 2x.
- **Casuals**: overtime and penalties are calculated on the base rate, without the 25% casual loading.

Rates differ between awards. These defaults are overridden by whichever award you select.

## Disclaimer

This tool gives **estimates for information only**. It is not legal or financial advice. Pay can differ by Modern Award, Enterprise Agreement and individual contract. Always check against your award or EA and the [Fair Work Ombudsman](https://www.fairwork.gov.au/).

## License

Licensed under [MITNC-1.1 (MIT + No Capture)](LICENSE), a source-available license
(not OSI-approved open source). See the [official MITNC-1.1 text](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE).
