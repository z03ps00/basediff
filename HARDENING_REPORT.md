# BaseDiff Hardening Report

Дата: 2026-08-09  
Change: `openspec/changes/basediff-hardening-infostart`  
Рекомендуемый version tag: **v1.0.1**

## Что было найдено

- Комментарий привилегированного режима в формулировке «обхода прав»
- `КраткоеПредставлениеОшибкиБезСекретов` только trim + truncate (без sanitization)
- USERGUIDE: устаревшая формулировка секретов «признак + усечённый хеш» (код уже presence-only)
- Нет разделов allowed-use / snapshot privacy; нет `SECURITY.md` / issue template
- Nested `.gitignore` не игнорировал `*.basediff` / `*.basediffprofile`

## Что изменено

- Hard-gate создания снимка: `Администрирование` **или** `ПолныеПрава` / `АдминистраторСистемы`
- Реальная очистка секретов в текстах ошибок
- README / USERGUIDE / Infostart docs согласованы с presence-only и допуском
- UI: постоянная надпись о конфиденциальности на `ФормаСозданияСнимка`
- `SECURITY.md`, `.github/ISSUE_TEMPLATE/bug_report.md`, gitignore снимков
- Заголовок `ObjectModule.bsl` — только технический контракт модулей (без посторонних пояснений)
- Пересобран `build/BaseDiff.epf`, опубликован SHA-256 рядом

## Какие файлы изменены

- `src/epf/BaseDiff/Ext/ObjectModule.bsl`
- `src/epf/BaseDiff/Forms/ФормаСозданияСнимка/Ext/Form.xml`
- `src/epf/BaseDiff/Forms/ФормаСозданияСнимка/Ext/Form/Module.bsl`
- `src/epf/BaseDiff/README.md`, `USERGUIDE.md`, `.gitignore`
- `src/epf/BaseDiff/SECURITY.md` (new)
- `src/epf/BaseDiff/.github/ISSUE_TEMPLATE/bug_report.md` (new)
- `docs/basediff-infostart.md`, `docs/basediff-infostart-short.md`
- `build/BaseDiff.epf`, `build/BaseDiff.epf.sha256`
- этот отчёт

## Secret handling

- Снимок: presence-only (`заполнено|` / `не заполнено|`) — без значения и без хеша
- Ошибки: `ОчиститьТекстОшибкиОтСекретов` → `КраткоеПредставлениеОшибкиБезСекретов`
- `Authorization:` маскируется целиком до разрыва строки (учитывает `Bearer <token>` с пробелом)

### Ручные кейсы sanitization (логика проверена)

| Вход | Ожидание | Статус |
|---|---|---|
| `Password=123` | `Password=***` | OK |
| `Пароль=qwerty` | `Пароль=***` | OK |
| `Authorization: Bearer abc` | `Authorization: ***` | OK (после фикса пробела) |
| `token=123&x=1` | `token=***&x=1` | OK |
| `https://user:pass@host/path` | `https://***:***@host/path` | OK |

## Snapshot privacy

- README: раздел «Конфиденциальность снимков»
- Форма создания: `НадписьКонфиденциальностьСнимка` (всегда видна, без модалки)
- Issue template / SECURITY.md запрещают production snapshots в Issues

## Privileged mode

- Комментарий: чтение служебных настроек для снимка
- Перед режимом: hard-check прав; без допуска — исключение, режим не включается
- На форме создания: ранняя проверка до закрытия диалога ОК

## Documentation

- Allowed use, backup WARNING, уточнённый AS IS, SHA-256 рекомендация — в README
- USERGUIDE: права на снимок, secrets presence-only, таблица кейсов sanitization
- Infostart MD: права и секреты без хеша

## Остаточные риски

- Невозможно технически гарантировать отсутствие всех PII в произвольных строковых настройках любой 1С-конфигурации
- Пользователь должен проверять snapshot перед передачей
- Принадлежность исключительных прав на исходный код должна быть подтверждена владельцем репозитория отдельно
- Бинарный EPF необходимо отдельно проверить владельцем перед публикацией на Infostart
- Sanitization эвристическая: неизвестные форматы секретов в тексте ошибки могут остаться

## Что проверить вручную перед release

- [ ] Я имею право публиковать весь исходный код
- [ ] Код не является служебным произведением без права публикации
- [ ] В исходниках и релизе нет чужого закрытого кода
- [ ] Релизный EPF собран из актуальных исходников этого тега
- [ ] Устраивает MIT и возможность перепродажи производных копий
- [ ] Проверен релизный архив / EPF / SHA-256
- [ ] Tag `v1.0.0` обновлён (ассеты + SHA-256), без `v1.0.1`

## Релизный version tag

`v1.0.0` (тот же номер; история и ассеты пересобраны)

### SHA-256 релизного EPF

```
fc6f106b150d1b360ebba50aa272d0d3059a3fc59d9da069f71283daa1f2196a  build/BaseDiff.epf
```

Файл контрольной суммы: `build/BaseDiff.epf.sha256` (также в release assets).
