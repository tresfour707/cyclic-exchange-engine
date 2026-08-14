# Авторское разрешение конфликтов

Помимо 78 обычных коммитов, в истории есть один merge-коммит с ручным разрешением
конфликтов:

- [9c70916c26df](https://github.com/sweetlife999/chain-of-trades-avito/commit/9c70916c26df591ee2d97a404759b7f3b017ff31) — объединение AI-антискама с параллельно добавленным ботом поддержки.

`git blame` актуального `main` относит к этому merge-коммиту четыре строки: объединённую
цель `Makefile` и комментарий к подключению антискам-worker в `cmd/api/main.go`.
Остальной код обеих веток не считается моим только из-за того, что я выполнил merge.

## Все merge-коммиты после PR #117

После MVP-мержа мой аккаунт выполнил ещё 11 merge-коммитов. Десять из них только
интегрируют готовые ветки и поэтому не учитываются как написанный мной код:

- [47a275e7d843](https://github.com/sweetlife999/chain-of-trades-avito/commit/47a275e7d843cbd355451ece6fc74ec0bbe6054d) — PR #119;
- [cc2c15e6bf60](https://github.com/sweetlife999/chain-of-trades-avito/commit/cc2c15e6bf603254afaaf6092015e4c822d1fc1b) — PR #128;
- [9c70916c26df](https://github.com/sweetlife999/chain-of-trades-avito/commit/9c70916c26df591ee2d97a404759b7f3b017ff31) — ручное разрешение конфликтов AI-worker;
- [9d5762272459](https://github.com/sweetlife999/chain-of-trades-avito/commit/9d5762272459de6455b3fcb5e3d007b79e804e34) — PR #131;
- [da11228d83fe](https://github.com/sweetlife999/chain-of-trades-avito/commit/da11228d83fe93075ffb50f180aa115cff8ad5e4) — PR #135;
- [b07fee44ab1e](https://github.com/sweetlife999/chain-of-trades-avito/commit/b07fee44ab1e7dfbea4b2ce7a9f98f1c531153da) — PR #136;
- [f119b371309d](https://github.com/sweetlife999/chain-of-trades-avito/commit/f119b371309d3f965c40b5e6a5a6fe61e51575bf) — PR #137;
- [e1f2ac174838](https://github.com/sweetlife999/chain-of-trades-avito/commit/e1f2ac174838ff8711044de032722c654562daa2) — PR #138;
- [78a6238cb056](https://github.com/sweetlife999/chain-of-trades-avito/commit/78a6238cb056c9ada5f716fc4c05b31ebc06ee2d) — PR #140;
- [69731a5fa271](https://github.com/sweetlife999/chain-of-trades-avito/commit/69731a5fa27182989a673984523900005afcec0d) — PR #147;
- [d6b4c0518a11](https://github.com/sweetlife999/chain-of-trades-avito/commit/d6b4c0518a113ce8981587a2dc300b3879a6d373) — PR #148.

Проверка актуального `main` показывает: только `9c70916c26df` владеет четырьмя
сохранившимися строками. У остальных десяти merge-коммитов собственных актуальных
строк нет; код относится к исходным коммитам авторов веток.
