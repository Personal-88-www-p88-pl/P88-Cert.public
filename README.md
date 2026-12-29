# P88 Sign

Aplikacja dla Windows x64 do podpisywania dokumentów XML (XAdES) i PDF (PAdES) z programów P88. Wydawcą jest P88 Spółka z o.o.

## Instalacja i aktualizacja

1. Zainstaluj oprogramowanie dostawcy podpisu. Certyfikat powinien być dostępny na Twoim koncie Windows.
2. Pobierz [P88-Sign.exe z ostatniego wydania](https://github.com/Personal-88-www-p88-pl/P88-Cert.public/releases/latest/download/P88-Sign.exe). We właściwościach pliku sprawdź podpis cyfrowy wydawcy P88 Spółka z o.o.
3. Uruchom plik i wybierz **Zainstaluj** lub **Zaktualizuj**. Aktualizacja z KaPla-Cert zachowa adres KaPli.
4. Wróć do programu w przeglądarce i wybierz podpis. Zezwól na otwarcie P88 Sign. Porównaj program, adres i numer próby. Zatwierdź tylko żądanie, które samodzielnie rozpoczynasz.
5. Wybierz certyfikat. Przy połączeniu HTTP w sieci lokalnej porównaj kod połączenia w obu oknach i potwierdź zgodność w przeglądarce. Jeden kod dotyczy całej partii. Gdy kody się różnią, anuluj podpis.
6. Sprawdź dokumenty i potwierdź podpis. PIN wpisz wyłącznie w oknie dostawcy podpisu. Wynik sprawdź w programie, z którego rozpoczęto podpisywanie.

## Połączenia

P88 Sign zapamiętuje osobny serwer dla każdego programu. Od wersji 1.3.0 można korzystać z HTTP w zaufanej sieci lokalnej, jeżeli program źródłowy obsługuje tę funkcję. Przy pierwszym połączeniu sprawdź dodatkowo kod serwera. P88 Sign zapamięta jego klucz. Zmianę klucza potwierdź z administratorem przed ponownym powiązaniem.

Szyfrowanie obejmuje wymianę dokumentów, skrótów i podpisów między P88 Sign a serwerem. Do ochrony całej sesji w przeglądarce służy HTTPS.

Aby zmienić adres, uruchom `%LOCALAPPDATA%\P88\Sign\P88-Sign.exe` i wybierz **Zmień serwer** przy nazwie programu.

Program można usunąć w **Ustawienia → Aplikacje → Zainstalowane aplikacje → P88 Sign → Odinstaluj**. Certyfikaty i sterowniki karty pozostaną na komputerze.

[Informacje i licencje bibliotek dołączonych do P88 Sign](THIRD-PARTY-NOTICES.txt)

Repozytorium jest publiczne. Nie zamieszczaj w nim dokumentów, danych osobowych, adresów serwerów ani odnośników do podpisu.
