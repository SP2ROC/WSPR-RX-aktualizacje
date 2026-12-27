# ROC-HF: aktualizacje programu

Gotowe wersje programu do płytki **ROC-HF (SP2ROC)**, dawniej WSPR-RX, na ESP32-S3.

Płytka z programem 2.30 lub nowszym sama sprawdza tu raz dziennie, czy jest nowa wersja. Na stronie odbiornika pojawia się wtedy opis zmian i przycisk **Aktualizuj**.

Starsza wersja: pobierz najnowszy plik `ROC-HF_….bin` i wgraj go na stronie odbiornika, zakładka **System**, „Aktualizacja z pliku (OTA)”. Ustawienia zostają.

- `wersja.txt`: numer, opis zmian i suma kontrolna najnowszej wersji, podpisane kluczem autora
- `ROC-HF_….bin` (do 2.38 `WSPR-RX_….bin`): program

Program jest na licencji GPLv3 i zawiera kod z WSJT-X (K1JT, K9AN, KA9Q) oraz KISS FFT (BSD, Mark Borgerding). O kod źródłowy zapytaj w zakładce Issues.
