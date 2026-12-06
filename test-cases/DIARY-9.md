# DIARY-9 — Сохранение истории на следующий календарный день

## Properties

- **Priority** — High
- **Severity** — Major
- **Behavior** — Positive

## Description

Проверка корректности отображения истории после клика на кнопку настроения на следующий день

## Pre-Conditions

https://app.qase.io/project/DIARY?suite=2&previewMode=modal&case=5 - первоначально должны быть выполнены и сохранены действия в разделе "Сегодня"

## Repro-Steps

- **1.** Войти под своим логином и паролем

- **2.** Открыть раздел "История" на следующий день после обязательного выполнения [https://app.qase.io/project/DIARY?suite=2&previewMode=modal&case=5](https://app.qase.io/project/DIARY?suite=2&previewMode=modal&case=5)

## Expected Condition

- **1.** Переадресация на раздел "Сегодня"

- **2.** В разделе "История" <u>**отображено предыдущее событие**</u> с:

  - Указанием даты, актуальная на момент выбора эмоции настроения
  - Указанием корректной выбору эмоции напротив даты
