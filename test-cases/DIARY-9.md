# DIARY-9 — Сохранение истории на следующий календарный день

## Description

Проверка корректности отображения истории после клика на кнопку настроения на следующий день

## Preconditions

https://app.qase.io/project/DIARY?suite=2&previewMode=modal&case=5 - первоначально должны быть выполнены и сохранены действия в разделе "Сегодня"

## Priority

High

## Severity

Major

## Behavior

Positive

## Type

Functional

## Is flaky

No

## Layer

Not set

## Automation status

Manual

## Status

Actual

## Suite ID

3

## Suite Title

Раздел "История"

## Created at

2026-08-26 21:18:46

## Is muted

No

## Шаги

### 1. Действие

Войти под своим логином и паролем

**Ожидаемый результат**

Переадресация на раздел "Сегодня"

### 2. Действие

Открыть раздел "История" на следующий день после обязательного выполнения [https://app.qase.io/project/DIARY?suite=2&previewMode=modal&case=5](https://app.qase.io/project/DIARY?suite=2&previewMode=modal&case=5)

**Ожидаемый результат**

В разделе "История" <u>**отображено предыдущее событие**</u> с:

- Указанием даты, актуальная на момент выбора эмоции настроения
- Указанием корректной выбору эмоции напротив даты
