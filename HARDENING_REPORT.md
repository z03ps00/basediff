# BaseDiff Hardening Report

## Найденные проблемы

- `НормализоватьURL()` оставлял query/fragment; credentials без схемы `user:pass@host` не снимались.
- JSON результата сравнения сохранял полные локальные пути исходных `.basediff` в блоке `Источник`.
- Формулировки privacy / presence-only требовали уточнения.

## Исправленные проблемы

- URL: удаление query, fragment, credentials со схемой и без схемы.
- JSON export: только имена файлов (`Файл1` / `Файл2`), без каталогов.
- README / USERGUIDE / SECURITY согласованы; остаточный риск URL path задокументирован.
- Версия обработки `1.0.1`.

## Изменённые файлы

- `Ext/ObjectModule.bsl` — URL sanitization, `ИмяФайлаБезКаталога`
- `Forms/Форма/Ext/Form/Module.bsl` — экспорт/чтение `Источник` без полных путей
- `README.md`, `USERGUIDE.md`, `SECURITY.md`, `HARDENING_REPORT.md`

## URL sanitization

Проверено вручную (зеркало алгоритма):

| Вход | Результат |
|---|---|
| `https://user:pass@example.com/path` | `https://example.com/path` |
| `user:pass@example.com/path` | `example.com/path` |
| `https://example.com/path?token=SECRET` | `https://example.com/path` |
| `https://example.com?apikey=SECRET` | `https://example.com` |
| `https://example.com/path#fragment` | `https://example.com/path` |
| `https://example.com/path?a=1&token=SECRET` | `https://example.com/path` |

Значения `pass` / `SECRET` / `fragment` в адрес не попадают.
E-mail вида `user@host` без `:` в userinfo не режется как credentials.

## Export privacy

Полные локальные пути исходных `.basediff` файлов
не включаются в JSON результата сравнения.

Сохраняются только имена файлов (`Файл1`, `Файл2`).

UI-подпись источника также показывает имена без каталогов.

## Secret handling

Пароли / токены / ключи: только `заполнено` / `не заполнено` (без значения и без хеша).

## Snapshot privacy

`.basediff` может содержать служебную / инфраструктурную / потенциально персональную информацию.
Production-снимки нельзя публиковать без проверки содержимого.

## Privileged mode

```text
safe mode check → admin permission check → privileged mode → гарантированное выключение
```

Привилегированный режим используется пользователем с административными полномочиями
для чтения служебных настроек, необходимых для формирования снимка.

## Documentation

- SECURITY.md: локальные пути; URL path residual risk; open secret = vulnerability
- USERGUIDE: блок `Источник` — только имена файлов

## Release integrity

- Version: 1.0.1
- Git tag: v1.0.1
- EPF rebuilt from current sources
- SHA-256: `121d9812e48712909c1220b286bc9eac93fe7f92b8f83877e979c595743b93f0  BaseDiff.epf`

## Остаточные технические риски

- Секрет в **path** URL может сохраняться (см. SECURITY.md).
- Классификация секретных полей зависит от провайдеров.
- Бинарный EPF сверять с SHA-256 перед Infostart.

## Требует ручной проверки владельцем

- право публиковать код под MIT;
- отсутствие кода работодателя/заказчика и чужих закрытых фрагментов;
- проверка релизного EPF и SHA-256;
- просмотр содержимого sample `.basediff` / JSON перед публичной демонстрацией.
