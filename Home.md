# Wiki: roscatalog

Katalog command MikroTik RouterOS API untuk Go — data katalog, `Plan` stream/poll,
adapter `rosrun`, dan error sentinel. **Baseline RouterOS v7.9+**.

## Daftar halaman (menuWiki)

1. [01 — Mulai](01-getting-started) — install, dial, daftar pertama
2. [02 — Catalog](02-catalog) — Builtin, Find, NewCatalog, Add/Replace/Extend
3. [03 — Custom Resources](03-custom-resources) — Table/Single/Tool + aksi tulis
4. [04 — Views](04-views) — mode view, proplist, Only/Raw/Presets, Listen-no-proplist
5. [05 — Realtime vs Poll](05-realtime) — Plan, Delivery, Poll, Stream, Events
6. [06 — Connection Layer](06-connection-layer) — Runner, Watch, Exec, Manager, Limiter
7. [07 — Status](07-status) — Status/WatchStatus, state machine, live result CHR
8. [08 — Fields](08-fields) — fields/ struct + helper FieldNames/Decode/DecodeAll/ArgsOf
9. [09 — Errors](09-errors) — sentinel errors + `errors.Is`
10. [10 — Testing](10-testing) — unit + live CHR, roscheck/rosverify
11. [11 — Migrasi MikroDash](11-mikrodash) — jalan pakai roscatalog di MikroDash
12. [Contoh kode (runnable)](Examples) — quickstart, live-status, custom-resource

Baseline: RouterOS **v7.9+**. Tidak ada `Version` — `Raw`/`Proplist`/`Only`
bisa jadi bridge untuk field lama. Repo juga punya `docs/` (Files tab) dengan
isi yang sama persis: https://github.com/quiqxiq/roscatalog/tree/main/docs

Release terakhir: **v0.3.0** — https://github.com/quiqxiq/roscatalog/releases/tag/v0.3.0
