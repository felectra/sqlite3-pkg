# sqlite3-pkg (felectra mirror)

felectra-контрольоване дзеркало офіційної **SQLite 3.45.3** amalgamation (public domain) для
source-build Fledge engine-образу. Повна провенанс-довідка й верифікація цілісності — [`PROVENANCE.md`](PROVENANCE.md).

Навіщо: прибрати залежність від `github.com/dianomic/sqlite3-pkg` (third-party SPOF без LICENSE).
Споживач: `felectra/felectra-deployment` → `build/fledge_build.sh` (клон за пінованим тегом+SHA).

Збірка (як робить engine): `./configure --enable-static … CFLAGS="<Fledge-tuning>" && make && make install`.
