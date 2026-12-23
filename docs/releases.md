# Release notes / Historia zmian

## 0.34.0 — 23 December / grudnia 2026

### English

- In Identities, select Hardware key (YubiKey) to generate ed25519-sk or import a resident key. No Terminal or Homebrew required.
- The dedicated OpenSSH agent loads saved handles automatically. Enter the FIDO2 PIN only when prompted and touch the flashing key to sign in.
- SSH and SFTP use only the selected key, including pinned external agent keys. Unplugging the key blocks new logins without switching to RSA. Existing sessions stay open.

### Polski

- W Tożsamościach wybierz Klucz sprzętowy (YubiKey), aby wygenerować ed25519-sk lub zaimportować klucz rezydentny. Nie potrzebujesz Terminala ani Homebrew.
- Własny agent OpenSSH automatycznie wczytuje zapisane uchwyty. Wpisz PIN FIDO2 tylko na żądanie i dotknij migającego klucza, aby się zalogować.
- SSH i SFTP używają wyłącznie wybranego klucza, również z zewnętrznego agenta. Odłączenie klucza blokuje nowe logowania bez przełączania na RSA. Otwarte sesje pozostają aktywne.

## 0.33.0 — 14 December / grudnia 2026

### English

- Save several SSH logins on one host. Reuse a single key across accounts and servers, or choose a different identity for each connection.
- Mark the default with a star. Give connections labels and colors, then choose one from the host library, a tab or Quick Connect (⌘K). SFTP and reconnects keep the selected account.
- Configure startup commands and administrator access per connection. Tunnels can follow the default or use a specific connection.
- Existing logins become default connections automatically. If you use iCloud, update all Macs before editing hosts with multiple connections.

### Polski

- Zapisz kilka kont SSH na jednym hoście. Używaj jednego klucza na wielu kontach i serwerach albo wybierz inną tożsamość dla każdego połączenia.
- Oznacz domyślne połączenie gwiazdką. Nadaj połączeniom nazwy i kolory, a następnie wybieraj je z biblioteki, z menu karty lub przez ⌘K. SFTP i wznowienie sesji zachowują wybrane konto.
- Ustaw polecenia startowe i dostęp administratora osobno dla każdego połączenia. Tunel może korzystać z połączenia domyślnego lub wskazanego na stałe.
- Dotychczasowe loginy automatycznie stają się połączeniami domyślnymi. Jeśli używasz iCloud, przed edycją hostów z wieloma połączeniami zaktualizuj wszystkie Maki.

## 0.32.0 — 10 December / grudnia 2026

### English

- Keep Both no longer depends on metadata for temporary files from concurrent downloads.
- Approve a saved MCP action once, for the current session, or always for one agent app and host. Manage shared actions and revoke remembered approvals in Settings → Agents → Actions.
- In Settings → General → Startup, choose to open a local terminal when PoliSSH starts. The host library remains the default; additional windows do not start extra terminals.
- Enter the server address first when adding a host. Leave the name blank to use the address as its name.
- Quick connect (⌘K) shows whether Return will connect to a host or switch to an existing session. The wide host list aligns tags in a column and shows jump-host names beside addresses. Sidebar selection now matches the active page for assistive technology.

### Polski

- Opcja „Zachowaj oba” przy pobieraniu nie zależy już od plików tymczasowych równoległych transferów.
- Zatwierdzaj zapisaną akcję MCP raz, do końca sesji albo na stałe dla jednej aplikacji i hosta. W Ustawienia → Agenci → Akcje wybierzesz udostępnione polecenia i cofniesz zgody.
- W Ustawienia → Ogólne → Uruchamianie możesz włączyć otwieranie lokalnego terminala przy starcie PoliSSH. Domyślnie nadal otwiera się biblioteka hostów. Kolejne okna nie uruchamiają dodatkowych terminali.
- Dodając host, zacznij od adresu serwera. Pozostaw nazwę pustą, aby użyć adresu jako nazwy.
- Szybkie połączenie (⌘K) pokazuje, czy Enter połączy z hostem, czy przełączy do otwartej sesji. Na szerokiej liście tagi mają osobną kolumnę, a nazwę hosta pośredniczącego widać obok adresu. Czytnik ekranu rozpoznaje aktywną pozycję panelu bocznego.

## 0.31.1 — 24 November / listopada 2026

### English

- The SFTP confirmation dialog now shows the destination folder and selected files immediately for uploads and downloads. Scroll through larger selections before adding them to the queue.

### Polski

- Okno potwierdzenia SFTP od razu pokazuje katalog docelowy i wybrane pliki przy wysyłaniu i pobieraniu. Dłuższe listy można przewijać przed dodaniem transferu do kolejki.

## 0.31.0 — 22 November / listopada 2026

### English

- Connect compatible clients using MCP `2026-07-28`. Earlier MCP versions remain supported.
- Keep the iCloud sync preference enabled when synchronization is temporarily unavailable. When iCloud is available again, choose **Sync now**.
- Built-in terminal suggestions and model settings have been removed. Manage external MCP clients under **Settings → Agents**.

### Polski

- Połącz zgodne klienty przez MCP `2026-07-28`. Wcześniejsze wersje MCP nadal są obsługiwane.
- Ustawienie synchronizacji iCloud pozostaje włączone, gdy synchronizacja jest chwilowo niedostępna. Gdy iCloud wróci, wybierz **Synchronizuj teraz**.
- Usunięto wbudowane podpowiedzi w terminalu i ustawienia modeli. Dostępem klientów MCP zarządzisz w **Ustawieniach → Agenci**.

## 0.30.0 — 21 November / listopada 2026

### English

- Add tags under **Organization** and use **Tags** in the library toolbar to filter hosts. Colored pills identify tags across hosts. When a row shows **+N**, select the host to see the remaining tags in Details.
- Click anywhere on a group header to expand or collapse it, including nested groups. Switch between list and tiles, look for the **Root** badge on hosts with configured root access, and use the ellipsis for host actions.
- Find connection, authentication, organization and advanced settings in collapsible sections. Related setup and file dialogs use the same form styling.

### Polski

- Dodawaj tagi w sekcji **Organizacja** i filtruj bibliotekę przez **Tagi** na pasku narzędzi. Kolorowe kapsułki ułatwiają rozpoznanie tych samych tagów na różnych hostach. Gdy wiersz pokazuje **+N**, zaznacz hosta, aby zobaczyć pozostałe tagi w szczegółach.
- Kliknij w dowolne miejsce nagłówka, aby rozwinąć lub zwinąć grupę, także zagnieżdżoną. Przełączaj listę i kafelki, sprawdzaj skonfigurowany dostęp po znaczniku **Root** i otwieraj akcje hosta pod wielokropkiem.
- Dane połączenia, uwierzytelnianie, organizacja i ustawienia zaawansowane mają zwijane sekcje. Powiązane formularze konfiguracji i operacji na plikach mają spójny wygląd.

## 0.29.0 — 21 November / listopada 2026

### English

- Run a saved command on up to ten SSH hosts and compare their results in one window. Hosts with matching output and exit codes appear together.
- Expand a group to inspect stdout, stderr and elapsed time. If the connection drops before the server confirms completion, PoliSSH shows an unknown outcome and keeps the output received so far.

### Polski

- Uruchom zapisane polecenie na maksymalnie dziesięciu hostach SSH i porównaj wyniki w jednym oknie. Hosty z identycznym wyjściem i kodem zakończenia pojawią się razem.
- Rozwiń grupę, aby sprawdzić stdout, stderr i czas wykonania. Jeśli połączenie urwie się przed potwierdzeniem zakończenia, PoliSSH pokaże „Wynik nieznany” i zachowa odebrane wyjście.

## 0.28.0 — 19 November / listopada 2026

### English

- Filter files by name pattern and review the selected items before an SFTP transfer.
- Ask for a command at the terminal cursor. Inline AI can ask a clarifying question. Enter inserts the suggestion for manual execution.
- Search shared servers by name, address or username in MCP settings and review connected agent apps.

### Polski

- Filtruj pliki według maski nazwy i przejrzyj zaznaczone elementy przed transferem SFTP.
- Poproś o polecenie przy kursorze terminala. AI może zadać pytanie pomocnicze. Enter wstawia propozycję do samodzielnego wykonania.
- W ustawieniach MCP wyszukuj udostępniane serwery po nazwie, adresie lub użytkowniku i przeglądaj aplikacje agentów.

## 0.27.5 — 19 November / listopada 2026

### English

- Keep the host list and scrollbar steady when opening a context menu near the bottom.
- Find host settings more easily with tabbed forms and searchable choices.
- Preserve file selection at the root folder, show available terminal actions, and use Enter in the snippet picker to insert a command or choose hosts.

### Polski

- Lista hostów i pasek przewijania pozostają na miejscu po kliknięciu prawym przyciskiem przy dolnej krawędzi.
- Zakładki i wyszukiwanie na listach wyboru ułatwiają dodawanie i edycję hostów.
- Panel plików zachowuje zaznaczenie w katalogu głównym. Terminal pokazuje dostępność akcji, a Enter w palecie poleceń wstawia polecenie lub otwiera wybór hostów.

## 0.27.4 — 19 November / listopada 2026

### English

- Show the jump host in the host library and connection view.

### Polski

- Pokazano host pośredniczący na liście hostów i w widoku połączenia.

## 0.27.3 — 17 November / listopada 2026

### English

- Fixed blank output from large Kitty graphics in the local terminal, including the KymaOS desktop on Retina displays.

### Polski

- Naprawiono pusty ekran przy wyświetlaniu dużych obrazów Kitty w lokalnym terminalu, w tym pulpitu KymaOS na ekranach Retina.

## 0.27.2 — 17 November / listopada 2026

### English

- Keep the selected terminal view when an SSH connection drops and reconnects.

### Polski

- Zachowano wybrany widok terminala po zerwaniu i ponownym nawiązaniu połączenia SSH.

## 0.27.1 — 15 November / listopada 2026

### English

- Fixed interrupted SFTP uploads that reported a conflict after a file had already reached the server. Resume verifies the contents and only skips an identical file.
- Redesigned transfer confirmation to show the selected items and destination in a compact native sheet.
- Moved transfer errors above the file list in Transfer Activity.

### Polski

- Naprawiono wznawianie wysyłania przez SFTP po zerwaniu połączenia tuż po zapisaniu pliku na serwerze. Wznowienie sprawdza zawartość i pomija wyłącznie identyczny plik.
- Okno potwierdzenia transferu pokazuje wybrane elementy i miejsce docelowe w kompaktowym układzie.
- Komunikaty błędów w Aktywności transferów są widoczne nad listą plików.

## 0.27.0 — 15 November / listopada 2026

### English

- Resume SFTP transfers for saved hosts after restarting PoliSSH. Large files can continue from verified ranges.
- Replace files and folders after the incoming copy is ready. If the server cannot confirm the final rename, transfer details show the recovery paths.
- Preview files with Quick Look, rename and change permissions in batches, compare folders and queue copies in one direction. Jump between Files and the terminal at the current folder.
- Download large files faster in Files mode over high-latency links. Copy folders with many small files with fewer requests.

### Polski

- Wznawiaj transfery SFTP zapisanych hostów po restarcie PoliSSH. Duże pliki mogą być kontynuowane od zweryfikowanych fragmentów.
- Zastępuj pliki i katalogi po skopiowaniu nowej wersji. Jeśli serwer nie potwierdzi końcowej zmiany nazwy, szczegóły transferu pokażą ścieżki odzyskiwania.
- Używaj Quick Look, zmieniaj grupowo nazwy i uprawnienia, porównuj katalogi i kolejkuj kopiowanie w jednym kierunku. Przechodź między panelem Pliki a terminalem z bieżącego katalogu.
- Pobieraj duże pliki szybciej w trybie Pliki na łączach o dużym opóźnieniu. Kopiowanie katalogów z wieloma małymi plikami wymaga teraz mniej żądań.

## 0.26.2 — 9 November / listopada 2026

### English

- SSH sessions now flag common confirmation prompts such as `[Y/n]`, `[y/N]` and `(yes/no)` in **Needs attention**.
- With response notifications enabled, PoliSSH can show a macOS banner for a background session even while the app is active.

### Polski

- Sesje SSH pokazują typowe pytania, takie jak `[Y/n]`, `[y/N]` i `(yes/no)`, w widoku **Wymaga uwagi**.
- Po włączeniu powiadomień o potrzebie odpowiedzi PoliSSH może pokazać baner macOS dla sesji w tle również wtedy, gdy aplikacja jest aktywna.

## 0.26.1 — 7 November / listopada 2026

### English

- Detect SSH agent sockets for 1Password, Bitwarden (direct and App Store versions), and Strongbox. Enable the agent in your password manager, refresh, and choose it from the Agent list without copying a socket path.
- Keep system and custom agents, existing settings, and a local selection shared by all agent profiles on this Mac.
- Fix the cramped authentication-method label in the host form.

### Polski

- Wykrywaj gniazda agentów SSH 1Password, Bitwarden (wersji bezpośredniej i z App Store) oraz Strongbox. Włącz agenta w menedżerze haseł, odśwież i wybierz go z listy Agent bez kopiowania ścieżki gniazda.
- Zachowujemy agenta systemowego, własne ścieżki i dotychczasowe ustawienia. Wybór jest lokalny i wspólny dla wszystkich profili agenta na tym Macu.
- Poprawiono ściśniętą etykietę sposobu logowania w formularzu hosta.

Apple Silicon · macOS 14+. Finish sessions and transfers before updating. / Przed aktualizacją zakończ sesje i transfery.

## 0.26.0 — 6 November / listopada 2026

### English

- Choose saved keys, SSH agents or password/interactive profiles explicitly in the host form.
- Inspect agent public identities and pin a specific key to a profile. Missing or rejected pinned keys do not silently switch to other keys or passwords.
- Configure a custom agent socket on this Mac, including 1Password, with bounded diagnostics and cancellable signing.
- Validate imported private keys and passphrases before replacing the draft. Inspect, copy or export public keys and explicitly add saved keys to the system agent.
- Distinguish SSH authentication success from an unavailable SFTP subsystem. Certificates, FIDO2 and agent forwarding remain unsupported.

### Polski

- W formularzu hosta jawnie wybierz zapisany klucz, agenta SSH albo profil hasła/logowania interaktywnego.
- Przeglądaj publiczne tożsamości agenta i przypisz konkretny klucz do profilu. Brak lub odrzucenie przypisanego klucza nie przełącza po cichu na inne klucze ani hasło.
- Ustaw własne gniazdo agenta na tym Macu, także 1Password. Diagnostyka ma limit czasu, a oczekiwanie na podpis można anulować.
- Import sprawdza klucz prywatny i passphrase przed zastąpieniem danych formularza. Przeglądaj, kopiuj i eksportuj klucze publiczne oraz świadomie dodawaj zapisane klucze do systemowego agenta.
- Rozróżniamy poprawne uwierzytelnienie SSH od niedostępnego SFTP. Certyfikaty, FIDO2 i przekazywanie agenta pozostają nieobsługiwane.

Apple Silicon · macOS 14+. Finish sessions and transfers before updating. / Przed aktualizacją zakończ sesje i transfery.

## 0.25.0 — 6 November / listopada 2026

### English

- More space for connection tabs: compact top controls, a + connection menu, unified Activity, and a searchable list of open connections.
- A clearer Needs attention page with a fixed heading, session count and explanatory empty state.
- Consistent terminal AI/search/split/action controls; host Terminal and Files buttons remain visible after startup and window resizing.
- Test connection, Cancel and Save share one host-form footer, with results above it.
- Recognizable Android icons in Tailscale, retaining online/offline indicators. Online does not confirm SSH access.

### Polski

- Więcej miejsca na karty połączeń: zwięzły górny pasek, menu +, wspólna Aktywność i wyszukiwanie otwartych połączeń.
- Czytelniejszy widok Wymaga uwagi: stały nagłówek, licznik sesji i opis pustego stanu.
- Spójne przyciski AI, wyszukiwania, podziału i akcji terminala. Przyciski Terminal i Pliki pozostają widoczne po starcie i zmianie rozmiaru okna.
- Sprawdź połączenie, Anuluj i Zapisz we wspólnym pasku formularza hosta, z wynikiem testu powyżej.
- Rozpoznawalne ikony Androida w Tailscale z oznaczeniami online/offline. Online nie potwierdza dostępu SSH.

Apple Silicon · macOS 14+. Finish sessions and transfers before updating. / Przed aktualizacją zakończ sesje i transfery.


## 0.24.0 — 6 November / listopada 2026

## English

- Open hosts directly in Files without starting a shell. Review upload/download destinations and use the shared docked transfer queue, focused keyboard controls and safe close confirmations.
- Remote editing checks server metadata and content before saving, preserving local edits and recovery safeguards after errors.
- Test SSH authentication and SFTP before saving a host, with normal host-key verification. Host setup has inline validation and collapsible advanced options.
- Discover Tailscale devices with search, online filtering, system/device icons and green Online indicators. Online does not guarantee SSH access.
- See program status and Needs attention, find snippets with Command-K, and follow the agent setup checklist. Program status requires program support; commands and writes retain existing approval rules.

## Polski

- Otwieraj hosty od razu w Plikach bez uruchamiania powłoki. Sprawdzaj katalog docelowy transferu i korzystaj ze wspólnej dokowanej kolejki, skrótów klawiaturowych oraz potwierdzeń przy zamykaniu.
- Edytor sprawdza metadane i treść na serwerze przed zapisem; zachowuje lokalne zmiany i zabezpieczenia odzyskiwania po błędach.
- Sprawdź logowanie SSH i SFTP przed zapisaniem hosta, z normalną weryfikacją klucza serwera. Formularz ma walidację przy polach i zwijane opcje zaawansowane.
- Wyszukuj urządzenia Tailscale z filtrem online, ikonami systemów/sprzętu i zielonym oznaczeniem Online. Online nie potwierdza dostępu SSH.
- Sprawdzaj status programów i widok Wymaga uwagi, wyszukuj snippety przez Command-K i korzystaj z checklisty konfiguracji agentów. Status wymaga wsparcia programu; polecenia i zapis nadal podlegają dotychczasowym zgodom.

Apple Silicon · macOS 14+. Finish sessions and transfers before updating. / Przed aktualizacją zakończ sesje i transfery.

## 0.23.0 — 1 November / listopada 2026

### English

- Follow active agent sessions in workspace tabs or open the resizable monitor using the compact MCP toolbar button (Shift-Command-M).
- Choose a session in the sidebar and see commands, live stdout/stderr and file-operation events in a read-only console. Review approvals, cancel work and disconnect sessions.
- Recent closed sessions and partial output remain available in memory until quitting. Output is bounded; file contents are not logged. Commands and writes still require one-time approval. Cancellation does not undo remote effects.

### Polski

- Śledź aktywne sesje agentów na kartach lub otwórz skalowalny podgląd małym przyciskiem MCP w pasku (Shift-Command-M).
- Wybierz sesję na liście i zobacz polecenia, wyniki oraz błędy na żywo i zdarzenia operacji na plikach w konsoli tylko do odczytu. Sprawdzaj zgody, anuluj operacje i rozłączaj sesje.
- Ostatnio zamknięte sesje i częściowe wyniki pozostają w pamięci do zamknięcia aplikacji. Wynik ma limit wielkości; zawartość plików nie jest logowana. Polecenia i zapis nadal wymagają jednorazowej zgody. Anulowanie nie cofa zmian na serwerze.

## 0.22.0 — 31 October / października 2026

English
- See when agents use MCP: open sessions, operations, approvals and results from the activity indicator.
- Filter by SSH session, review requests, cancel operations and disconnect agent sessions. File-read paths stay in memory; file contents are not logged. Command output appears after completion.
- Find MCP access, agent apps and shared servers in separate Settings → Agents tabs.
- Fix intermittent incomplete MCP responses on macOS.

Polski
- Sprawdź, kiedy agenci korzystają z MCP: otwórz sesje, operacje, zgody i wyniki ze wskaźnika aktywności.
- Filtruj według sesji SSH, sprawdzaj prośby, anuluj operacje i rozłączaj sesje agentów. Ścieżki odczytów pozostają w pamięci; zawartość plików nie jest zapisywana w historii. Wyniki poleceń pojawiają się po zakończeniu.
- Znajdź dostęp MCP, aplikacje agentów i udostępnione serwery w osobnych zakładkach Ustawienia → Agenci.
- Poprawiono sporadyczne niepełne odpowiedzi MCP na macOS.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.21.2 — 31 October / października 2026

English
- See which servers are available to agents: shared hosts show an MCP badge in the connection list and tiles.
- Badges update immediately when you enable/disable MCP or change shared hosts in Settings → Agents. Existing connection and approval settings are preserved.

Polski
- Sprawdź, które serwery są dostępne dla agentów: udostępnione hosty mają oznaczenie MCP na liście i kafelkach połączeń.
- Oznaczenia zmieniają się od razu po włączeniu/wyłączeniu MCP lub zmianie udostępnionych serwerów w Ustawienia → Agenci. Dotychczasowe ustawienia połączeń i wymaganych zgód pozostają zachowane.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.21.1 — 31 October / października 2026

English
- Fix MCP initialization with interactive clients such as Codex. Requests now receive responses immediately while the connection remains open.
- MCP remains off by default. Enable it in Settings → Agents and reconnect your client. Shared servers, credentials and approval requirements are unchanged.

Polski
- Poprawiono inicjalizację MCP w interaktywnych klientach, takich jak Codex. Żądania otrzymują teraz odpowiedź od razu, bez zamykania połączenia.
- MCP pozostaje domyślnie wyłączone. Włącz je w Ustawienia → Agenci i połącz klienta ponownie. Udostępnione serwery, poświadczenia i wymagane zgody pozostają bez zmian.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.21.0 — 31 October / października 2026

English
- Connect agents through MCP. Enable it in Settings → Agents, choose shared SSH servers and copy connection setup for Codex or Claude. MCP is off by default and works locally on this Mac.
- Agents can browse and read remote files using their own SSH sessions. File saves, single-file copies and every command require your one-time approval in PoliSSH.
- Review requests and results, revoke individual connections or switch MCP off without closing your own sessions. Cancellation does not roll back remote effects; inspect unknown outcomes before retrying.

Polski
- Połącz agentów przez MCP. Włącz je w Ustawienia → Agenci, wybierz udostępnione serwery SSH i skopiuj konfigurację dla Codex lub Claude. MCP jest domyślnie wyłączone i działa lokalnie na tym Macu.
- Agenci mogą przeglądać i czytać zdalne pliki we własnych sesjach SSH. Zapis plików, kopiowanie pojedynczych plików i każde polecenie wymagają Twojej jednorazowej zgody w PoliSSH.
- Sprawdzaj prośby i wyniki, cofaj dostęp wybranym połączeniom lub wyłącz MCP bez zamykania własnych sesji. Anulowanie nie cofa zmian na serwerze; sprawdź nieznany wynik przed ponowieniem operacji.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.20.0 — 27 October / października 2026

PoliSSH 0.20.0 — public beta / publiczna beta

English
- Create nested host groups, move groups between parents and arrange siblings in your own order.
- Browse a collapsible tree in the sidebar and group manager. Use group menus to create subgroups, edit, move, reorder and delete groups; search groups and select hosts in the editor.
- Deleting a group keeps its hosts and moves its subgroups one level up. Configuration backups and iCloud records preserve hierarchy and order.
- Update all syncing Macs to 0.20.0 before editing groups: older versions can discard hierarchy metadata. Two-Mac synchronization remains experimental. Export a backup before updating.

Polski
- Twórz zagnieżdżone grupy hostów, przenoś je między grupami nadrzędnymi i ustawiaj własną kolejność.
- Korzystaj ze zwijanego drzewa w panelu bocznym i menedżerze grup. Menu grup pozwala tworzyć podgrupy, edytować, przenosić, zmieniać kolejność i usuwać grupy; edytor umożliwia wyszukiwanie grup i wybór hostów.
- Usunięcie grupy zachowuje hosty i przenosi podgrupy poziom wyżej. Kopie konfiguracji i rekordy iCloud zachowują hierarchię i kolejność.
- Przed edycją grup zaktualizuj wszystkie synchronizowane Maki do 0.20.0: starsze wersje mogą zgubić dane hierarchii. Synchronizacja dwóch Maków pozostaje eksperymentalna. Przed aktualizacją wyeksportuj kopię danych.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.19.3 — 24 October / października 2026

PoliSSH 0.19.3 — public beta / publiczna beta

English
- Administrator passwords are saved only after a confirmed root login that actually used the password. Rejected passwords and unused passwords for passwordless sudo are not saved.
- After a failed attempt, choose **Switch to root…** again to enter a replacement, including when an older version saved an incorrect password. If sudo keeps prompting, cancel the attempt or wait for its timeout before retrying.
- Saved administrator passwords remain local to this Mac and require Touch ID or the Mac login password when retrieved. Terminal elevation does not change SFTP permissions.

Polski
- Hasło administratora jest zapisywane dopiero po potwierdzonym wejściu na roota z jego użyciem. Błędne hasła i nieużyte hasła przy sudo bez hasła nie są zapisywane.
- Po nieudanej próbie ponownie wybierz **Przejdź na root…**, aby podać nowe hasło, także gdy starsza wersja zapisała błędne. Jeśli sudo nadal pyta o hasło, anuluj próbę albo poczekaj na upłynięcie limitu czasu przed ponowieniem.
- Zapisane hasła administratora pozostają lokalne na tym Macu, a odczyt wymaga Touch ID lub hasła logowania do Maca. Przejście terminala na root nie zmienia uprawnień SFTP.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.19.2 — 22 October / października 2026

PoliSSH 0.19.2 — public beta / publiczna beta

English
- Fixed password and Duo/PAM sign-in by preferring keyboard-interactive authentication when supported, matching OpenSSH. Avoids a failed password-only attempt before the interactive flow.
- Reuse the saved password once for a single hidden Password prompt. Verification codes and other prompts still require your response; an outdated password can be corrected interactively.
- Acknowledge empty authentication rounds without showing a blank sign-in dialog.
- Verified MIT SSH sign-in, reconnect and SFTP directory listing over VPN. Other MFA providers have not been verified live.

Polski
- Poprawiono logowanie hasłem z Duo/PAM: gdy serwer je udostępnia, aplikacja wybiera logowanie keyboard-interactive, tak jak OpenSSH. Pomija wcześniejszą nieudaną próbę samym hasłem.
- Zapisane hasło jest używane jeden raz przy pojedynczym ukrytym pytaniu Password. Kody i pozostałe pytania nadal wymagają odpowiedzi; nieaktualne hasło można poprawić podczas logowania.
- Puste rundy uwierzytelniania są potwierdzane bez wyświetlania pustego okna.
- Sprawdzono logowanie SSH, ponowne połączenie i listę katalogu SFTP MIT przez VPN. Innych dostawców MFA nie sprawdzono na żywo.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.19.1 — 21 October / października 2026

PoliSSH 0.19.1 — public beta / publiczna beta

English
- Fixed configuration export failing when a saved host has incomplete connection details, such as an empty username or whitespace in its address. Backups now preserve those entries without changing their values; they still need correction before connecting.
- Export results now appear beside the Export button, with the saved file path and Show in Finder. Errors are clearly labelled as export failures.
- Verified saving to Downloads, reading the resulting backup and preserving incomplete hosts during restore. Existing IDs are still skipped and never overwritten.

Polski
- Poprawiono błąd eksportu konfiguracji przy zapisanych hostach z niekompletnymi danymi połączenia, np. pustym użytkownikiem lub białym znakiem w adresie. Kopia zachowuje takie wpisy bez zmiany ich wartości; przed połączeniem nadal trzeba je poprawić.
- Wynik eksportu jest teraz przy jego przycisku, ze ścieżką pliku i opcją Pokaż w Finderze. Błędy są jednoznacznie opisane jako błędy eksportu.
- Sprawdzono zapis do Downloads, odczyt utworzonej kopii i zachowanie niekompletnych hostów przy przywracaniu. Istniejące ID nadal są pomijane i nigdy nie są nadpisywane.

Limits / Ograniczenia
- Configuration backups do not include passwords, private keys, passphrases, server trust, recordings or app preferences. JSON is not encrypted: protect host addresses and commands, and back up your keys separately.
- Kopie konfiguracji nie zawierają haseł, kluczy prywatnych, fraz kluczy, zaufania do serwerów, nagrań ani preferencji. JSON nie jest szyfrowany: chroń adresy i polecenia, a klucze zabezpiecz osobno.
- iCloud synchronization remains experimental. / Synchronizacja iCloud pozostaje eksperymentalna.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.19.0 — 21 October / października 2026

PoliSSH 0.19.0 — public beta / publiczna beta

English
- New offline What’s New window in Polish and English. It opens once for each new app version, including first installation, and can be reopened from PoliSSH → What’s New. Includes recent release highlights and a link to the full release history.
- Fixed a macOS accessibility crash when reading the status after configuration export or restore. Verified export to a file, restoration into an empty library, duplicate skipping and persistence after restarting.

Polski
- Nowe okno Co nowego, dostępne offline po polsku i angielsku. Pokazuje się raz dla nowej wersji, także przy pierwszej instalacji. Można wrócić do niego przez PoliSSH → Co nowego. Zawiera ostatnie zmiany i link do pełnej historii wydań.
- Poprawiono awarię dostępności macOS przy odczycie komunikatu po eksporcie lub przywróceniu konfiguracji. Sprawdzono eksport do pliku, odtworzenie w pustej bibliotece, pomijanie duplikatów i zachowanie danych po restarcie.

Limits / Ograniczenia
- Configuration backups add missing entries; they do not overwrite existing IDs. Passwords, private keys, passphrases, server trust, recordings and app preferences are not included. JSON is not encrypted: protect host addresses and commands, and back up your keys separately.
- Kopia konfiguracji dodaje brakujące wpisy; nie nadpisuje istniejących ID. Nie zawiera haseł, kluczy prywatnych, fraz kluczy, zaufania do serwerów, nagrań ani preferencji. JSON nie jest szyfrowany: chroń adresy i polecenia, a klucze zabezpiecz osobno.
- Remote editor recovery copies require manual cleanup. SFTP saves use two renames, not an atomic transaction or server lock; a disconnect between them may require manual recovery. / Kopie odzyskiwania w edytorze usuwa się ręcznie. Zapis SFTP używa dwóch zmian nazwy, bez atomowej transakcji i blokady; zerwanie między nimi może wymagać ręcznego odzyskania.
- iCloud synchronization remains experimental. / Synchronizacja iCloud pozostaje eksperymentalna.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.18.0 — 20 October / października 2026

PoliSSH 0.18.0 — public beta / publiczna beta

English
- Back up configuration from Settings → Backup. Preview and restore hosts, groups, credential profile metadata, snippets and tunnels without overwriting existing entries. Passwords and private keys are not included; protect the exported file because addresses and commands may be sensitive.
- Import more of your OpenSSH configuration: basic Host patterns and negation, bounded Include files, quoted IdentityFile paths and a single named ProxyJump. Importing private keys into Keychain requires explicit selection. ProxyCommand and Match exec are never executed.
- Remote editor saves retain the previous file as a recovery copy, preserve owner/group and POSIX permissions, and reject detected conflicts, symlinks and unwritable originals. Failed replacements attempt recovery while the server remains reachable.

Polski
- Kopia konfiguracji w Ustawienia → Kopia danych. Podejrzyj i przywróć hosty, grupy, metadane profili logowania, snippety i tunele bez nadpisywania istniejących wpisów. Hasła i klucze prywatne nie trafiają do kopii; chroń plik, ponieważ adresy i polecenia mogą być poufne.
- Rozszerzony import OpenSSH: podstawowe wzorce Host i negacja, ograniczona obsługa Include, ścieżki IdentityFile w cudzysłowach oraz pojedynczy nazwany ProxyJump. Import kluczy prywatnych do Pęku kluczy wymaga osobnego zaznaczenia. ProxyCommand i Match exec nigdy nie są wykonywane.
- Edytor zdalny zachowuje poprzedni plik jako kopię do odzyskania, utrzymuje właściciela, grupę i uprawnienia POSIX oraz odrzuca wykryte konflikty, dowiązania symboliczne i pliki bez prawa zapisu. Przy błędzie podejmuje próbę przywrócenia, jeśli serwer jest nadal dostępny.

Limits / Ograniczenia
- Remote text editing supports UTF-8 up to 2 MiB. SFTP replacement uses two renames, not an atomic transaction or server lock. A disconnect between renames may require recovering the original from its backup path. Recovery copies require manual cleanup; replacement does not copy ACLs or extended attributes.
- Edytor obsługuje UTF-8 do 2 MiB. Zapis SFTP korzysta z dwóch zmian nazwy, bez atomowej transakcji i blokady serwera. Zerwanie połączenia pomiędzy nimi może wymagać odzyskania oryginału ze ścieżki kopii. Kopie usuwa się ręcznie; nowy plik nie przejmuje ACL ani rozszerzonych atrybutów.
- iCloud synchronization remains experimental. / Synchronizacja iCloud pozostaje eksperymentalna.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.17.1 — 20 October / października 2026

PoliSSH 0.17.1 — public beta / publiczna beta

English
- Added a Beta badge in the workspace and public beta information in About PoliSSH.
- Added bundled third-party license texts and Help menu access.
- Added Help, Privacy and bug-report links.
- Marked iCloud synchronization as experimental pending verification between two Macs.
- Updated Polish/English installation, backup, troubleshooting and release documentation.

Polski
- Dodano etykietę Beta w oknie aplikacji i informację o publicznej becie w panelu O PoliSSH.
- Dodano licencje bibliotek w paczce i dostęp do nich w menu Pomoc.
- Dodano odnośniki do instrukcji, prywatności i zgłaszania błędów.
- Synchronizację iCloud oznaczono jako eksperymentalną do czasu sprawdzenia na dwóch Macach.
- Uaktualniono polskie i angielskie instrukcje instalacji, kopii danych, diagnostyki i historii zmian.

Apple Silicon · macOS 14+. Finish active sessions and transfers before updating.
Apple Silicon · macOS 14+. Przed aktualizacją zakończ sesje i transfery.

## 0.17.0 — 20 October / października 2026

Public beta for Apple Silicon, macOS 14+. [Download and installation](index.md).

- Signed, notarized distribution outside the App Store and signed Sparkle updates; manual checks and optional automatic checks in Polish and English.
- Direct SFTP without a shell, grouped transfers and automatic retries of temporary failures. Completed files are kept; known partial files restart from the beginning.
- Inline AI command suggestions with ⌘I, reviewed before insertion and never automatically executed. Optional provider discovery and model selection.
- Terminal text-size shortcuts, pattern/regex highlighting, paste review, clickable file references, shell integration, history and completion notifications.
- Compact remote editor with syntax detection and local-copy export; refinements to snippets, dialogs, transfer activity and narrow layouts.

Publiczna beta na Apple Silicon, macOS 14+.

- Podpisana i notaryzowana aplikacja poza App Store oraz podpisane aktualizacje Sparkle; ręczne i opcjonalne automatyczne sprawdzanie w PL/EN.
- Bezpośrednie SFTP bez powłoki, grupowanie transferów i ponawianie błędów przejściowych. Ukończone pliki pozostają; częściowe zaczynają się od początku.
- Sugestie poleceń AI przy kursorze przez ⌘I: najpierw przegląd, potem wstawienie bez automatycznego wykonania. Wykrywanie opcjonalnych dostawców i wybór modelu.
- Skróty rozmiaru tekstu, wzorce i regexy, podgląd wklejania, klikane ścieżki, integracja powłoki, historia i powiadomienia.
- Kompaktowy edytor z wykrywaniem składni i lokalną kopią; usprawnienia poleceń, dialogów, aktywności transferów i wąskich układów.

The beta's [known limits](status.md) apply, including experimental iCloud. / Obowiązują [ograniczenia bety](status.md), w tym eksperymentalny iCloud.

## 0.16.1 — 11 October / października 2026

Searchable snippets with a separate preview, explicit execution controls and deletion confirmation. / Wyszukiwalna biblioteka poleceń z osobnym podglądem, jawnymi akcjami wykonania i potwierdzeniem usunięcia.

This version has no automatic updater. Install the current beta manually once. / Ta wersja nie ma aktualizatora; jednorazowo zainstaluj bieżącą betę ręcznie.
