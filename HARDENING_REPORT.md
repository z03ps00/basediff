# BaseDiff Hardening Report

## Найденные проблемы

- `НормализоватьURL()` оставлял query string и fragment в адресе снимка
  (в т.ч. `?token=`, `?apikey=`, `#section`, а также `host?query` без `/`).
- Формулировки docs местами слишком широко обещали «секреты = presence-only»
  без явного предупреждения про инфраструктуру / PII.
- Release notes `v1.0.0` содержали широкую формулировку presence-only.

## Исправленные проблемы

- Полное удаление query / fragment / `user:password@` при нормализации URL.
- Булевы признаки `СодержалПараметрыЗапроса` / `СодержалФрагмент` /
  `СодержитУчетныеДанные` без значений.
- README / USERGUIDE / SECURITY / Issue Template / Release Notes согласованы.
- Версия обработки `1.0.1` (tag `v1.0.1`, без перезаписи `v1.0.0`).

## Изменённые файлы

- `Ext/ObjectModule.bsl` — URL sanitization + флаги
- `README.md`, `USERGUIDE.md`, `SECURITY.md`
- `.github/ISSUE_TEMPLATE/bug_report.md`
- `HARDENING_REPORT.md`
- `build/release/v1.0.1/*` (EPF, SHA-256, sources, notes)

## URL sanitization

Правило: в `Адрес` попадают только схема + хост + путь.

Ручная проверка (зеркало алгоритма, 21 кейс, fails=0):

| Вход | Результат |
|---|---|
| `…/path?token=ABC` | `…/path` |
| `…?apikey=SECRET` | `…` (хост без query) |
| `https://user:password@host/path` | `https://host/path` |
| `…/path#section` | `…/path` |
| `…/path?id=123&mode=test` | `…/path` |
| `user:pass@…/v1/data?token=…#section` | `…/v1/data` |
| `?token=`, `?access_token=`, `?apikey=`, `?api_key=`, `?secret=`, `?sig=`, `?signature=`, `?code=`, `?auth=`, `?session=`, `?ticket=` | значения не попадают в адрес |

## Secret handling

Пароли / токены / ключи: только `заполнено` / `не заполнено` (без значения и без хеша).
Legacy `заполнено|<hex>` нормализуется при чтении/сравнении.

## Snapshot privacy

`.basediff` может содержать служебную, инфраструктурную и потенциально
персональную информацию (имена пользователей ИБ, e-mail, hosts, БД,
username СУБД без пароля, узлы обмена, IB id, метаданные конфигурации).
Production-снимки нельзя публиковать без проверки содержимого.

## Privileged mode

Цепочка без изменений:

```text
safe mode check → admin permission check → privileged mode → гарантированное выключение
```

Привилегированный режим используется пользователем, имеющим административные
полномочия, для чтения служебных настроек, необходимых для формирования снимка.

## Documentation

- README: сеансы агрегированно; явный список возможного содержимого снимка
- USERGUIDE: disclaimer согласован с README (оговорка про запрет ограничения ответственности законом)
- SECURITY.md: production `.basediff` / credentials / PII; открытый секрет = vulnerability
- Issue Template: предупреждение про production snapshot и credentials

## Release integrity

- Tag: `v1.0.1` (не перезаписывать `v1.0.0`)
- Версия в `СведенияОВнешнейОбработке`: `1.0.1`
- Артефакты: `BaseDiff.epf` + `BaseDiff.epf.sha256` + sources + LICENSE

SHA-256 релизного EPF:

```
2910e90d079af589cf420c1cbaa0cf479289dc6012cc0a6a9b2c89dbdefa36c4  build/BaseDiff.epf
```

## Остаточные технические риски

- Классификация «секретного» поля зависит от кода провайдеров; неклассифицированное
  строковое поле может попасть в снимок как обычное значение.
- Hostname без схемы нормализуется упрощённо.
- Бинарный EPF нужно сверять с SHA-256 перед Infostart.

## Требует ручной проверки владельцем

Владелец должен самостоятельно подтвердить, что:

- имеет право публиковать весь исходный код;
- проект не содержит исходники работодателя или заказчика;
- проект не содержит закрытые фрагменты клиентской конфигурации;
- отсутствуют чужие материалы с несовместимой лицензией;
- он имеет право распространять проект под MIT License;
- собранный EPF проверен отдельно от исходников;
- SHA-256 релизного EPF совпадает с опубликованным файлом.

## Рекомендуемый tag

`v1.0.1`
