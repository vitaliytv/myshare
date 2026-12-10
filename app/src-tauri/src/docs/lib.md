---
type: Rust Module
title: lib.rs
resource: app/src-tauri/src/lib.rs
docgen:
  crc: e6393f93
  model: openai-codex/gpt-5.5
  score: 55
  issues: no-overview,short-behavior,best-of-2:retry-lost
---

## Поведінка

Команда `is_dev_build` повідомляє інтерфейсу, чи збірка debug, щоб не запускати updater у режимі розробки. Desktop використовує Tauri updater і перезапуск застосунку.

## Гарантії поведінки

- Read-only: не виконує операцій запису (ФС/БД).
