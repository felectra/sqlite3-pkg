# Provenance — felectra/sqlite3-pkg

felectra-контрольоване дзеркало **офіційної SQLite amalgamation** для source-build engine-образу
(`felectra/felectra-deployment` → `build/fledge_build.sh`). Замінює прямий клон
`github.com/dianomic/sqlite3-pkg` (SPOF третьої сторони — та сама Dianomic, що вивела з ладу
`archives.fledge-iot`; репо без LICENSE-файлу).

## Джерело (авторитетне, перевірене)

| Поле | Значення |
|---|---|
| Продукт | `sqlite-autoconf-3450300.tar.gz` |
| Версія | SQLite **3.45.3** |
| Звідки | `https://sqlite.org/2024/sqlite-autoconf-3450300.tar.gz` (офіційний, valid TLS) |
| SHA256 tarball | `b2809ca53124c19c60f42bf627736eae011afdcc205bb48270a5ee9a38191531` |
| SQLITE_SOURCE_ID | `2024-04-15 13:34:05 8653b758870e6ef0c98d46b3ace27849054af85da891eb121e9aaa537f1e8355` |

**Верифікація цілісності:** `SQLITE_SOURCE_ID` — це SHA3-256-відбиток вихідників, публікований самим
проєктом SQLite. Він ІДЕНТИЧНИЙ тому, що містив `dianomic/sqlite3-pkg` (проти якого Fledge будувався
досі), тобто цей мірор байт-еквівалентний перевіреному baseline — жодної зміни поведінки SQLite.

## Ліцензія

- **SQLite (`sqlite3.c`, `sqlite3.h`, `shell.c`, `sqlite3ext.h`) — PUBLIC DOMAIN** (SQLite blessing;
  див. https://sqlite.org/copyright.html). Вільно використовувати/дзеркалити/розповсюджувати.
- Autotools-скафолд (`configure`, `config.guess`, `config.sub`, `install-sh`, `ltmain.sh`, `compile`,
  `depcomp`, `missing`, `aclocal.m4`) — стандартні GNU-файли під власними permissive-ліцензіями
  (GPL з autoconf-винятком / MIT-подібні), що дозволяють розповсюдження у складі дистрибутиву.

Оригінального копірайтного коду Dianomic тут НЕМАЄ — це офіційний SQLite-дистрибутив.

## Оновлення (bump SQLite)

1. Завантажити новий `sqlite-autoconf-<N>.tar.gz` з sqlite.org; звірити SHA256 з published + перевірити
   `SQLITE_SOURCE_ID` у `sqlite3.h`.
2. Замінити вміст, оновити цей PROVENANCE, коміт + новий анотований тег `sqlite-<ver>`.
3. Оновити пінований SHA у `felectra/felectra-deployment` `build/fledge_build.sh`.
