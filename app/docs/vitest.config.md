---
type: JS Module
title: vitest.config.js
resource: app/vitest.config.js
docgen:
  crc: 70ce6b2b
  model: openai-codex/gpt-5.5
  score: 55
  issues: no-overview,short-behavior,best-of-2:retry-lost
---

## Поведінка

Vitest компілює Vue-компоненти обох версій спільного пакета, щоб тести updater працювали з реальним composable.

## Гарантії поведінки

- Read-only: не виконує операцій запису (ФС/БД).
