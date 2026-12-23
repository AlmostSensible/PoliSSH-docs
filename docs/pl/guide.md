# Instrukcja obsługi

Instrukcja publicznej bety 0.17.0 i nowszych, macOS 14+ i Apple Silicon. Zobacz [dostępność](../status.md).

## Aktualizacje poza App Store

Od wersji 0.17.0 natywna aplikacja ma **PoliSSH → Sprawdź aktualizacje…**. W **Ustawienia → Ogólne → Aktualizacje** można włączyć lub wyłączyć automatyczne sprawdzanie. Instalacja wymaga potwierdzenia i ponownego uruchomienia aplikacji; wcześniej zakończ sesje i transfery.

Wersje 0.16.1 i starsze nie zawierają aktualizatora. Pierwszą wersję z aktualizacjami zainstaluj ręcznie: rozpakuj oficjalną paczkę ZIP i skopiuj `PoliSSH.app` do katalogu Aplikacje, zastępując poprzednią aplikację po jej zamknięciu. Późniejsze wydania można instalować przez aktualizator. Dostępne paczki opisuje [strona dostępności](../status.md). Wersja deweloperska SwiftPM nie zawiera aktualizatora.

## Pierwsze połączenie

1. Otwórz aplikację i wybierz **Nowy host**.
2. Wpisz adres serwera i sprawdź port SSH (domyślnie `22`) oraz użytkownika. Jeśli pozostawisz nazwę pustą, PoliSSH zapisze host pod jego adresem.
3. Wybierz profil uwierzytelniania albo dodaj go w sekcji **Tożsamości**.
4. Opcjonalnie wybierz **Sprawdź domyślne**, aby sprawdzić logowanie SSH i SFTP przed zapisem. Zapisz i otwórz **Terminal** lub **Pliki**; Pliki nie uruchamiają powłoki.
5. Przy pierwszym połączeniu porównaj odcisk klucza SSH ze znaną, zaufaną wartością otrzymaną od administratora serwera.
6. Odpowiedz na pytania o hasło, passphrase klucza lub uwierzytelnianie interaktywne.

Po połączeniu wybierz **Terminal**, **Pliki** albo **Terminal + pliki**. Przełączanie widoku zachowuje połączenie i stan paneli plików.

Szybkie połączenie otworzysz przez `⌘K`. Przykład:

```text
ssh user@example.com -p 2222
```

Możesz też podać `user@example.com` lub wyszukać zapisany host albo sesję. Zapisany host korzysta ze swojego profilu. **Połącz bez zapisywania** korzysta z ssh-agent i nie dodaje hosta do biblioteki. `example.com` jest przykładowym adresem — zastąp go własnym serwerem.

W palecie `⌘K` podpowiedź przy Enter wskazuje, czy połączysz się z hostem, czy przejdziesz do otwartej sesji.

## Hosty i uwierzytelnianie

Kliknij nagłówek grupy, aby ją rozwinąć lub zwinąć. Dotyczy to także grup zagnieżdżonych. Biblioteka ma widok listy oraz kafelków. Znacznik **Root** oznacza skonfigurowany dostęp root, a wielokropek otwiera akcje hosta. Otwarcie terminala przełącza na sesję tego samego połączenia, nie innego konta na tym hoście. Na szerokiej liście tagi mają osobną kolumnę, a na wąskiej są pod adresem. Jeśli połączenie korzysta z hosta pośredniczącego, jego nazwa jest widoczna przy adresie.

Dodawaj tagi w sekcji **Organizacja** w formularzu hosta. Filtr **Tagi** jest na pasku narzędzi biblioteki. Kolorowe kapsułki ułatwiają rozpoznanie tagów. Jeśli przy hoście widać **+N**, zaznacz go, aby zobaczyć wszystkie tagi w **Szczegółach**.

### Dwa konta, jeden klucz

![Edycja hosta: operator i root używają tego samego agenta SSH. Gwiazdka oznacza konto domyślne.](../assets/connections-pl.png)

1. Zapisz klucz raz w sekcji **Tożsamości**. Otwórz edycję hosta, np. `prod`. W sekcji **Połączenia** wpisz `deploy` i wybierz zapisaną tożsamość.
2. Kliknij **Dodaj połączenie** i wpisz `ops`. Nowy wiersz korzysta z domyślnej tożsamości, bez kopiowania klucza. Możesz też użyć tego samego loginu z dwiema różnymi tożsamościami.
3. Gwiazdką wybierz domyślne połączenie. **Sprawdź domyślne** testuje właśnie ten wiersz. Pod ikoną suwaków ustaw nazwę, kolor, polecenie startowe i dostęp administratora. Zmiana loginu czyści ustawienia polecenia i administratora. W menu **…** możesz usunąć połączenie inne niż domyślne.
4. Zapisz hosta. Wybierz konto z menu połączeń przy hoście lub wyszukaj `ops@prod` przez `⌘K`. Z menu kontekstowego karty otworzysz obok drugie konto. Pliki i wznowienie sesji zachowują wybrane konto. Tunel może korzystać z połączenia domyślnego lub wskazanego na stałe.

**Przed zmianą domyślnego konta:** udostępnianie przez MCP dotyczy całego hosta i korzysta z domyślnego połączenia. Sprawdź najpierw dostęp agentów.

**Istniejące hosty i iCloud:** dotychczasowy login staje się domyślny bez ponownego importowania kluczy. Przed edycją zaktualizuj wszystkie Maki, bo starsza wersja może nadpisać dodatkowe wiersze. iCloud synchronizuje całą listę razem z hostem. Nie edytuj jednocześnie tego samego hosta na dwóch Macach. Jeśli brakuje przypisanej tożsamości, przywróć ją lub wybierz inną — aplikacja nie podstawi innego klucza.

### Rodzaje tożsamości

Profile w sekcji **Tożsamości** można przypisywać do wielu hostów:

| Metoda | Co przygotować |
| --- | --- |
| Hasło | Hasło konta SSH. |
| Klucz OpenSSH | Klucz prywatny i jego passphrase, jeśli jest zaszyfrowany. Aplikacja może wygenerować klucz Ed25519 i wyeksportować jego część publiczną. |
| Klucz sprzętowy (YubiKey) | Klucz FIDO2 z obsługą EdDSA oraz wbudowany agent PoliSSH. |
| ssh-agent | Działający agent z wczytanym odpowiednim kluczem. |
| Keyboard-interactive | Odpowiedzi na pytania serwera, w tym obsługiwane pytania 2FA. |

W formularzu hosta wybierz tożsamość dla każdego loginu. **Sprawdź domyślne** weryfikuje uwierzytelnienie SSH i SFTP przed zapisem; niedostępność SFTP jest osobnym wynikiem od błędnego logowania.

Panel agenta pokazuje publiczne tożsamości, algorytmy i odciski SHA-256. **Użyj klucza** tworzy profil przypisany do jednej publicznej tożsamości. Jeżeli klucza brakuje albo serwer go odrzuci, połączenie zatrzymuje się zamiast próbować innego klucza lub hasła. Starsze profile bez przypisania zachowują próbowanie dostępnych kluczy. Przy wielu kluczach wybierz konkretny, aby uniknąć limitu prób na serwerze.

Dla systemowego agenta wybierz **Systemowy** z listy **Agent**. Dla 1Password, Bitwarden (wersji bezpośredniej lub z App Store) albo Strongbox włącz agenta SSH w danej aplikacji, wybierz **Odśwież** w PoliSSH i wskaż wykrytego dostawcę. Wykrywanie sprawdza standardowe lokalizacje gniazd; obecność na liście nie gwarantuje odpowiedzi agenta ani dostępności kluczy. Dla innych agentów wybierz **Własny agent…**, wklej ścieżkę gniazda i wybierz **Zastosuj**. Ustawienie dotyczy wszystkich profili agenta na tym Macu i nie synchronizuje się. Dotychczasowe ustawienia pozostają bez zmian; wykrywanie nie przełącza dostawcy automatycznie. PoliSSH nie zmienia konfiguracji OpenSSH ani ustawień dostawcy. Podpisywanie może wymagać zgody dostawcy i można je anulować.

Zapisany klucz można zaimportować albo wygenerować jako Ed25519. Import zaszyfrowanego klucza wymaga poprawnego hasła przed zastąpieniem danych formularza. Po imporcie/generowaniu sprawdź, skopiuj lub wyeksportuj klucz publiczny. **Dodaj zapisany klucz do systemowego agenta** jest świadomą akcją dla obsługiwanych kluczy; kluczami zewnętrznego dostawcy zarządza się w jego aplikacji. Nie dodano eksportu klucza prywatnego, automatycznej instalacji na serwerze, certyfikatów ani przekazywania agenta.

Hasła i klucze prywatne są zapisywane w pęku kluczy macOS. Usuwanie profilu pokazuje zależne hosty i wymaga potwierdzenia. Hosty pozostają zapisane, ale przed kolejnym połączeniem trzeba wybrać inne uwierzytelnianie. Otwarte sesje pozostają aktywne.

Sekcja **Znane hosty** pokazuje zapamiętane odciski serwerów. Zapomnienie odcisku wymaga potwierdzenia i powoduje ponowne pytanie przy następnym połączeniu. Zmieniony klucz nie jest akceptowany automatycznie.

### YubiKey bez Terminala

1. Podłącz klucz FIDO2. W **Tożsamości → Nowa tożsamość → Metoda** wybierz **Klucz sprzętowy (YubiKey)**. Jeśli podłączasz go już po otwarciu formularza, kliknij **Odśwież**. Wykrycie urządzenia nie potwierdza jeszcze obsługi EdDSA.
2. Domyślnie **Generuj ed25519-sk** tworzy klucz **nierezydentny**. Do logowania potrzebujesz urządzenia i uchwytu zapisanego w Pęku kluczy. Sam plik publiczny nie pozwoli odzyskać uchwytu. Zanim usuniesz profil lub zmienisz Maca, zadbaj o inną metodę dostępu.
3. Aby zapisać poświadczenie na urządzeniu, przed generowaniem zaznacz **Klucz rezydentny** i potwierdź. Anulowanie edycji ani usunięcie profilu nie usuwa poświadczenia z urządzenia. Na drugim Macu wybierz **Importuj klucze rezydentne** i wskaż właściwy odcisk SHA-256. Import nie odtworzy klucza nierezydentnego.
4. Jeżeli pojawi się okno PIN FIDO2, wpisz PIN urządzenia, nie hasło SSH. PoliSSH nie zapisuje PIN-u. Dotknij klucza, gdy miga. Wybierz **Kopiuj klucz publiczny** lub **Eksportuj…**, a następnie **Zapisz**. Tylko klucz publiczny należy dodać do uprawnionego konta na serwerze. PoliSSH sam nie zmienia serwera.
5. Przypisz zapisaną tożsamość do połączenia. Wbudowany agent OpenSSH działa niezależnie od ustawień agenta systemowego i wczytuje uchwyty po zapisie oraz przy uruchomieniu. Nowe połączenia SSH i SFTP wymagają podpisu wybranego klucza. Odłączenie nie zamknie otwartej sesji, ale uniemożliwi nowe logowanie bez przełączania na RSA.

Przy włączonej synchronizacji Pęku kluczy uchwyt podlega tym samym ustawieniom co zapisane klucze SSH. Prywatny materiał kryptograficzny pozostaje na urządzeniu. Eksport konfiguracji nie zawiera uchwytu.

**Alternatywnie:** jeśli masz już klucz w zewnętrznym agencie OpenSSH z obsługą FIDO, wybierz metodę **ssh-agent** i **Użyj klucza** przy właściwym odcisku `sk-ssh-ed25519@openssh.com`. Nie importuj uchwytu jako zwykłego klucza prywatnego.

### Import konfiguracji OpenSSH

W menu **…** biblioteki hostów wybierz **Importuj konfigurację SSH…**. Wskaż plik konfiguracji UTF-8 lub wklej jego treść, sprawdź podgląd i ostrzeżenia, a następnie wybierz **Importuj zaznaczone**. Istniejące hosty pozostają zapisane, a duplikaty są pomijane.

Importer odczytuje konkretne wpisy `Host` z `HostName`, `User` i `Port`. Nie stosuje wzorców, dziedziczonych ustawień, kluczy ani pozostałych dyrektyw. Importowane hosty używają ssh-agent; przed połączeniem sprawdź ich ustawienia i w razie potrzeby przypisz profil uwierzytelniania.

## Terminal

Domyślnie PoliSSH otwiera bibliotekę hostów. Włącz **Ustawienia → Ogólne → Uruchamianie → Otwieraj lokalny terminal przy uruchomieniu**, aby przy następnym starcie otworzyć terminal na tym Macu zamiast biblioteki. Kolejne okna nie otwierają terminala automatycznie.

Otwieraj wiele kart połączeń. `⌘T` tworzy lokalny terminal. Przycisk podziału pozwala umieścić panele obok siebie albo nad sobą. Kliknij panel, aby kierować do niego akcje terminala i wstawiane polecenia.

`⌘F` wyszukuje w wyjściu terminala. Czcionkę, kursor, historię ekranu i zachowanie myszy zmienisz w **Ustawienia → Terminal**. Wyłącz **Używaj Option jako Meta**, jeśli chcesz wpisywać polskie znaki z Option.

W menu **…** wybierz **Zapisuj sesję**, aby wskazać miejsce zapisu logu. To samo menu pozwala zatrzymać nagrywanie. Log zawiera wyjście terminala i może obejmować treść poleceń.

### Ponowne połączenie

Automatyczne wznawianie SSH jest domyślnie włączone. Po utracie transportu aplikacja pokazuje odliczanie z możliwością anulowania. Wykonuje do pięciu prób po 2, 4, 8, 16 i 30 sekundach. **Połącz ponownie** rozpoczyna próbę od razu.

Wznowienie otwiera nową powłokę w tej samej karcie, zachowując widoczną historię. Automatyczne wznowienie nie powtarza poleceń startowych i nie wznawia automatycznie transferów, tuneli ani nagrywania. Początkowe błędy uwierzytelniania i tożsamości serwera nie są automatycznie ponawiane. Aby proces zdalny przetrwał utratę połączenia, potrzebuje odpowiedniego środowiska na serwerze, np. osobno skonfigurowanej sesji tmux.

## Nowe narzędzia terminala

Poniższych kontrolek może nie być w starszej kompilacji. Jeśli nie podano inaczej, dotyczą terminali lokalnych oraz SSH.

### Podświetlanie wzorców i regexy

Otwórz **Ustawienia → Terminal → Podświetlanie wzorców**. Każda reguła ma przełącznik, wzorzec, kolor i dwie opcje:

- **Regex** interpretuje wzorzec jako wyrażenie regularne. Po wyłączeniu szuka tekstu dosłownie.
- **Aa** rozróżnia wielkość liter.

Przykłady:

| Wzorzec | Regex | Efekt |
| --- | --- | --- |
| `ERROR` | Wyłączony | Dopasowuje także fragment dłuższego słowa. |
| `\bERROR\b` | Włączony | Dopasowuje całe słowo `ERROR`. |
| `\b(ERROR|WARNING)\b` | Włączony | Dopasowuje jeden z dwóch poziomów komunikatu. |
| `\b(?:\d{1,3}\.){3}\d{1,3}\b` | Włączony | Podświetla tekst podobny do IPv4; nie sprawdza poprawności zakresów adresu. |
| `\bsuccess\b` | Włączony | Dopasowuje `success`, ale pomija fragment nazwy `.sudo_as_admin_successful`. |

Nowe reguły domyślne dopasowują całe słowa. Wcześniej zapisane reguły literalne pozostają literalne. Limit to 12 reguł po 128 znaków. Dopasowanie działa w poszczególnych widocznych wierszach i nie łączy tekstu przez zawinięcie linii. Puste dopasowania są pomijane. Błędny regex pokazuje komunikat. Reguła przekraczająca limit czasu zostaje wstrzymana z ostrzeżeniem do czasu edycji reguł.

Podświetlenie nie zmienia wyjścia terminala, kopiowanego tekstu ani atrybutów ANSI. Nakładka pomija wiersze z tekstem dwukierunkowym.

### Podgląd wklejania

**Sprawdzaj wklejanie wielu wierszy** jest domyślnie włączone. Wklejenie znaków końca linii lub sterujących otwiera podgląd — przez klawiaturę, menu kontekstowe lub skonfigurowane wklejanie prawym przyciskiem.

**Anuluj** niczego nie wysyła. **Wklej** wysyła dokładnie przejrzaną zawartość schowka. Zależnie od obsługi bracketed paste przez powłokę, znaki końca linii mogą wykonać polecenia. Rozłączenie unieważnia otwarty podgląd.

### Klikalne pliki i błędy

Przytrzymaj `⌘` i kliknij wykryte odwołanie, np.:

```text
/var/log/nginx/error.log
config.php:42
config.php:42:7
```

Zdalny plik UTF-8 otworzy się w edytorze SFTP. Numer wiersza i opcjonalnej kolumny ustawią kursor w odpowiednim miejscu. Ścieżki absolutne działają bez znajomości katalogu. Ścieżki względne wymagają zgłoszenia bieżącego katalogu przez integrację z powłoką albo OSC 7; aplikacja nie zgaduje go ze znaku zachęty. Linki mają subtelne podkreślenie i kursor wskazującej dłoni. Pliki lokalne otwierają się w domyślnej aplikacji macOS.

### Integracja z powłoką i historia poleceń

Przy **gotowym znaku zachęty zsh albo Bash 4.4+** wybierz **… → Włącz integrację z powłoką…** i przeczytaj opis. Nie włączaj jej wewnątrz edytora ani działającego programu.

Integracja dodaje tymczasowe hooki do bieżącej powłoki, bez zmiany plików startowych. **… → Bloki poleceń** otwiera panel ostatnich 100 komend wraz z katalogiem, czasem i kodem wyjścia. Zaznacz wpis, aby skopiować komendę albo znaleźć ją w terminalu. Wynik pozostaje w terminalu — zaznacz go tam do kopiowania lub wyjaśnienia z AI.

`⌘⌥↑` / `⌘⌥↓` przechodzą między znacznikami promptów w historii ekranu. **Wyczyść** usuwa zakończone i przerwane wpisy, zachowując działające polecenie. **Wyłącz integrację z powłoką** usuwa dodane hooki zsh albo przywraca poprzednie ustawienia promptu Bash.

Historia pozostaje w pamięci sesji i nie jest synchronizowana z iCloud. Po wznowieniu połączenia włącz integrację ponownie. Zagnieżdżone powłoki i przekazywanie znaczników przez tmux/screen nie są inicjalizowane automatycznie. Gdy powłoka nie przekaże znacznika końca, aplikacja nie wymyśla kodu wyjścia; rozłączenie oznacza niezakończone polecenie jako przerwane.

### Powiadomienia o zakończeniu

W **Ustawienia → Terminal** włącz **Powiadom o zakończeniu długiego polecenia** i zezwól na powiadomienia macOS. Polecenie trwające co najmniej 10 sekund może powiadomić, gdy sesja jest w tle. Wiadomość zawiera host/sesję, czas i kod wyjścia bez treści komendy. Kliknięcie wybiera sesję, jeśli nadal jest otwarta. Tryb skupienia macOS może odroczyć dostarczenie.

## Pliki i transfery SFTP

Wybierz **Pliki** albo **Terminal + pliki**. Panel lokalny i zdalny pokazują własne bieżące katalogi. Korzystaj z okruszków ścieżki oraz przycisków wstecz/dalej. Menu **…** panelu zawiera odświeżanie, sortowanie, opcje widoku, ukryte pliki, nowy plik/katalog i **Przejdź do katalogu…**. Ulubione foldery znajdziesz w menu ścieżki.

Możesz wybrać listę, ikony albo kolumny. Dwuklik otwiera katalog. `⌘` i `⇧` służą do zaznaczania wielu pozycji. **Return/Enter** rozpoczyna zmianę nazwy zaznaczonego elementu; kolejny Enter zapisuje, a Escape anuluje. **Delete** otwiera potwierdzenie trwałego usunięcia.

Przeciągnięcie z panelu lokalnego do zdalnego wysyła pliki; w przeciwną stronę je pobiera. Upuszczenie na katalog wybiera go jako cel. Przeciągnięcie wewnątrz jednego panelu przenosi elementy do wybranego folderu. Te same operacje są dostępne z menu kontekstowego.

Panel **Transfery** otworzysz z **Aktywności** (ikona pulsu) w pasku aplikacji. Pokazuje operacje ze wszystkich połączeń, postęp, stan, anulowanie i ponowienie. Pauza zatrzymuje zadania oczekujące; rozpoczęte kończą się normalnie. Globalny limit równoległości jest w **Ustawienia → SFTP**. Po błędzie lub anulowaniu w celu mogą pozostać pliki częściowe; błędy przejściowe są domyślnie ponawiane do dwóch razy (Ustawienia → SFTP). Ukończone pliki pozostają, a znane pliki częściowe zaczynają się od początku. Anulowane transfery wymagają jawnego ponowienia.

Włącz maski w filtrze plików i wpisz wzorzec, np. `*.log`. Kliknij **Zaznacz wyniki**, aby zaznaczyć pasujące pliki. Rozwiń listę w oknie potwierdzenia transferu, aby sprawdzić zaznaczenie.

### Konflikty nazw

| Decyzja | Co się stanie |
| --- | --- |
| Scal | Dla konfliktu dwóch folderów: zachowuje elementy istniejące tylko w celu i pyta o konflikty dzieci. |
| Zastąp | Zastępuje istniejący element. W przypadku folderu może zastąpić całą zawartość folderu docelowego. |
| Zachowaj oba | Nadaje przychodzącemu elementowi wolną nazwę z numerem. |
| Pomiń | Pozostawia ten element docelowy bez zmian. |
| Zatrzymaj | Zatrzymuje pozostałe elementy bieżącej partii; rozpoczęte transfery kontynuują pracę. |

**Zastosuj do wszystkich** dotyczy bieżącej partii, z osobnymi decyzjami dla plików i folderów. Wysyłanie i pobieranie zachowują źródła. Jeśli odtworzenie poprzedniego celu po błędzie zastąpienia nie powiedzie się, komunikat zawiera ścieżkę odzyskiwania.

## Edytor plików zdalnych

Dwuklik zdalnego pliku tekstowego UTF-8 albo **Edytuj plik** otwiera edytor. Obsługiwane są pliki do 2 MB. Można wybrać składnię, włączyć zawijanie, śledzić wiersz i kolumnę oraz korzystać z automatycznego wcięcia, także dla tabulatorów i CRLF.

Po edycji użyj **Zapisz na serwerze** (`⌘S`). Do czasu zapisu zmiany pozostają w edytorze. Aplikacja sprawdza zmianę zawartości zdalnej przed wysłaniem i pyta przed zamknięciem niezapisanych zmian. Możesz wyeksportować lokalną kopię wersji oryginalnej lub edytowanej. Błąd wysyłania zachowuje obie wersje do odzyskania. Kontrola konfliktu nie blokuje równoległego zapisu przez inne aplikacje.

**Kompaktowy edytor:** nagłówek zawiera **Zapisz**, a **…** udostępnia ponowne wczytanie i zapis lokalnej kopii. Pasek stanu zawiera składnię, zawijanie, kodowanie oraz pozycję kursora. Aktywny wiersz jest podświetlony na całej szerokości.

Edycja SFTP korzysta z uprawnień pierwotnego konta SSH, także po przejściu terminala na root.

## Biblioteka poleceń

Otwórz **Polecenia** w panelu bocznym. Zaznacz wpis, aby zobaczyć pełny tekst. Możesz wyszukiwać, kopiować oraz edytować i usuwać pozycje przez menu akcji. Usuwanie wymaga potwierdzenia.

Dla bieżącego, połączonego terminala:

- **Wstaw** umieszcza tekst w powłoce do edycji, bez Enter.
- **Wykonaj** wysyła polecenie i Enter.

W **Uruchom na hostach…** wybierz do dziesięciu serwerów i sprawdź polecenie oraz adresy. **Zbierz wyniki** grupuje identyczne odpowiedzi z tym samym kodem zakończenia. Rozwiń wiersz, żeby zobaczyć adresy, czas dla każdego hosta i osobne strumienie stdout i stderr. Polecenie działa bez terminala, z limitem pięciu minut i 512 KiB na strumień. Jeśli po wysłaniu polecenia połączenie się urwie bez potwierdzenia zakończenia, zobaczysz „Wynik nieznany”. Wyniki są dostępne do zamknięcia okna.

Do poleceń wymagających wpisywania tekstu wybierz **Terminale interaktywne**. Ten tryb otwiera osobny terminal dla każdego hosta. Oba tryby korzystają ze zwykłego uwierzytelniania i weryfikacji odcisku serwera, pomijają polecenia startowe hosta i wymagają ręcznego zatwierdzenia każdego nowego uruchomienia.

Każde połączenie może mieć własne zatwierdzone polecenie startowe. Jego zmiana wymaga ponownego zatwierdzenia; automatyczne wznowienie połączenia go nie powtarza.

## Tunele i host pośredniczący

Utwórz profil w sekcji **Tunele** i uruchom go przez aktywne połączenie SSH:

| Typ | Przykładowe zastosowanie |
| --- | --- |
| Przekierowanie lokalne | Dostęp do usługi zdalnej przez port na Macu. |
| Przekierowanie zdalne | Udostępnienie usługi osiągalnej lokalnie przez nasłuch na serwerze. |
| Dynamiczny SOCKS5 | Użycie SSH jako proxy SOCKS dla skonfigurowanego klienta. |

Przed uruchomieniem sprawdź adres nasłuchu, porty i cel. „Lokalne” oraz „zdalne” opisują stronę nasłuchującą. Serwer SSH może ograniczać forwarding.

Jeśli łączysz się przez bastion, ustaw pojedynczego **Hosta pośredniczącego** w edycji hosta docelowego. Połączenie pośrednie ma własne uwierzytelnianie i sprawdzanie tożsamości.

## Dostęp administratora

Użyj **… → Przejdź na root…** albo jawnie włącz przejście po nowym połączeniu w ustawieniach hosta. Wybierz sudo lub su. Zapisane hasło administratora znajduje się w osobnym, lokalnym wpisie pęku kluczy; odczyt wymaga Touch ID lub hasła logowania do Maca. Hasło nie trafia do iCloud ani eksportu.

Hasło jest zapisywane dopiero po potwierdzonym wejściu na roota z jego użyciem. Po nieudanej próbie ponownie wybierz **Przejdź na root…**, aby podać nowe hasło, także gdy starsza wersja zapisała błędne. Jeśli sudo nadal pyta o hasło, anuluj próbę albo poczekaj na upłynięcie limitu czasu przed ponowieniem. Sudo bez hasła nie zapisuje nieużytego hasła.

Nagrywanie zatrzymuje się przed wymianą hasła administratora. `exit` opuszcza podwyższoną powłokę. Przejście terminala na root nie podnosi uprawnień SFTP. Automatyczne wznowienie połączenia nie ponawia początkowego przejścia na root.

## Zewnętrzni agenci (MCP)

Otwórz **Ustawienia → Agenci** i włącz **Udostępnij PoliSSH przez MCP**. Wybierz hosty, które chcesz udostępnić, i dodaj nazwane połączenie. W przypadku Codexa wybierz **Kopiuj polecenie połączenia** i uruchom je w terminalu. W przypadku innych klientów użyj **Kopiuj konfigurację**. Skopiowane ustawienia wskazują prywatny plik poświadczeń na tym Macu.

Połączenie obsługuje MCP `2026-07-28` i wcześniejsze wersje. W **Ustawienia → Agenci → Akcje** udostępnij zapisany snippet (np. `uptime`). Przy pierwszym żądaniu sprawdź polecenie i wybierz **Raz**, **Do końca sesji** albo **Zawsze**. Zgoda dotyczy tylko tej aplikacji, tego hosta i niezmienionej akcji. Możesz ją cofnąć w sekcji **Akcje**. Edycja polecenia usuwa udostępnienie i zapamiętane zgody. Własne polecenia agenta, zapis plików i transfery nadal wymagają osobnego potwierdzenia. Aby odebrać dostęp, unieważnij połączenie w **Ustawieniach → Agenci**.

## Ustawienia i dane

| Karta ustawień | Co zmienia |
| --- | --- |
| Ogólne | Język polski/angielski i motyw ciemny/jasny/systemowy. |
| SFTP | Lokalny katalog startowy i globalny limit równoległych transferów. Katalog startowy dotyczy nowych paneli lokalnych. |
| Agenci | Połączenia MCP i udostępnione hosty. |
| Terminal | Czcionka, paleta, kursor, klawiatura/mysz, wznowienie, historia ekranu i dzwonek; wzorce, podgląd wklejania i powiadomienia. |
| iCloud | Eksperymentalna, opcjonalna synchronizacja w przygotowanej i podpisanej aplikacji. |
| Skróty | Lista skrótów klawiaturowych. |

Konfiguracja hostów znajduje się w SQLite w `~/Library/Application Support/PoliSSH`; sekrety przechowuje pęk kluczy macOS. Opcjonalna synchronizacja iCloud jest eksperymentalna. W podpisanej wersji 0.34.0 wybierz **Ustawienia → iCloud → Synchronizuj przez iCloud**. Na każdym Macu włącz też Pęk kluczy iCloud. Zobacz [dostępność iCloud](../status.md#icloud). Stan synchronizacji konfiguracji sam w sobie nie potwierdza synchronizacji sekretów.

## Skróty klawiaturowe

| Skrót | Akcja |
| --- | --- |
| `⌘K` | Szybkie połączenie i wyszukiwanie hosta/sesji. |
| `⌘T` | Nowy lokalny terminal. |
| `⌘W` | Zamknięcie aktywnej karty połączenia. |
| `⌘F` | Wyszukiwanie hostów lub wyjścia terminala, zależnie od widoku. |
| `⌃⌘S` | Pokaż/ukryj panel boczny. |
| `⌘N` | Dodaj hosta z biblioteki hostów. |
| `⇧⌘N` | Nowe okno. |
| `⌘,` | Ustawienia. |
| Return / Escape | Zapisz/anuluj zmianę nazwy pliku. |
| `⌘S` | Zapisz w edytorze zdalnym. |
| `⌘⌥↑` / `⌘⌥↓` | Poprzedni/następny znacznik promptu. |

Zobacz [rozwiązywanie problemów](troubleshooting.md), jeśli napotkasz błąd.

## Obecne ograniczenia

Podpisana aplikacja z notaryzacją Apple jest dostępna jako publiczna beta. Nie zaimplementowano Mosh, Telnet ani połączeń szeregowych. Import OpenSSH obejmuje podstawowe pola hosta, a nie cały język konfiguracji. Transfery nie wznawiają automatycznie plików częściowych; dowiązania symboliczne i pliki specjalne są odrzucane przed zapisem. Edytor obsługuje UTF-8 do 2 MB. Root w terminalu nie zmienia uprawnień SFTP. Integracja z powłoką dotyczy bieżącej sesji i nie konfiguruje trwałości tmux.

Dostępność funkcji opisuje [informacja o wersji](../status.md).

## Wersja 0.24.0: pliki, test połączenia i Tailscale

Zobacz dwujęzyczną [instrukcję obszaru plików](../files-workspace.md): połączenie bez powłoki, skróty, podgląd transferu, anulowanie i konflikty edycji. [Statusy, akcje i Tailscale](../workspace-automation.md) opisują statusy programów, wymagane odpowiedzi, snippety i konfigurację agentów.

## Wersja 0.25.0: kompaktowy obszar roboczy

Karty połączeń mają więcej miejsca w kompaktowym pasku okna. **+** otwiera menu nowego połączenia, lokalnego terminala lub hosta. **Aktywność** łączy uwagę, transfery i agentów; **…** zawiera wyszukiwalną listę otwartych połączeń i akcje sesji. Logo znajduje się w panelu bocznym.

**Wymaga uwagi** ma stały nagłówek, liczbę sesji i wyjaśnienie pustej listy. Zakończone wyniki nadal można oznaczyć jako przeczytane; oczekujące programy pozostają do zmiany stanu. Wyszukiwanie, podział i pozostałe akcje terminala tworzą jedną kompaktową grupę. W formularzu hosta **Testuj połączenie**, **Anuluj** i **Zapisz** są w jednym pasku na dole, a wynik testu nad nimi. Przyciski Terminal/Pliki pozostają widoczne po zmianie rozmiaru okna. Urządzenia Android w Tailscale mają ikonę robota; online nadal nie potwierdza dostępu SSH.
