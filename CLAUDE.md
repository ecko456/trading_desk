# Trading Desk: poznámky pro Clauda

Claude Code si tenhle soubor načte sám na začátku každé session. Je v něm, kde jsme
skončili, jak je projekt poskládaný a jak s ním pracovat. Podrobnosti k Hindsightu jsou
ve `static/hindsight/CLAUDE.md`.

Dokumentace pro uživatele je v `README.md` a `INSTALL.md`.

## Oddělené projekty

Od 1. 10. 2026 je **tenhle repozitář jen Trading Desk**. Odměny mají vlastní repozitáře
s vlastním `CLAUDE.md` a pracuje se na nich v samostatných sessions.

| projekt | repozitář | na serveru | klon na serveru |
|---|---|---|---|
| **Trading Desk (tady)** | `ecko456/trading_desk` | vlastní subdoména (dřív `/trading/`) | `/root/trading_desk` |
| Odměny, verze 2 | `ecko456/odmeny_v2` | vlastní subdoména (dřív `/odmeny_v2/`) | `/root/odmeny_v2` |
| Odměny, ostrá verze 1.0 | `ecko456/odmeny` | ze serveru smazané 9. 12. 2026 | — |
| Evidence toku dílů | `ecko456/evidence_toku_dilu` | ze serveru smazaná 9. 12. 2026 | — |

- Subdomény, bránu s heslem (seznam povolených IP) a certifikát nastavuje `deploy/rozcestnik.sh`
  v repozitáři `odmeny_v2`. Brána chrání celou adresu Trading Desku, i `atas.php` a `hr.php`.
- Odměny 1.0 a Evidence toku dílů uživatel 9. 12. 2026 ze serveru smazal (kód, data, conf, cron
  Evidence, klony v `/root`). Data jsou v archivu `/root/archiv-odmeny1-evidence-2026-12-09.tar.gz`
  (Odměny 1.0 šifrované). Repozitáře na GitHubu zůstávají. Po odstranění nefunguje
  `ODMENY_KOPIE=1` v instalaci Odměn v2 (kopírovala ostrá data z 1.0).

Když uživatel v téhle session chce něco v Odměnách, připomeň mu, ať otevře session
nad repozitářem `odmeny_v2`.

Po každé větší práci **aktualizuj sekci „Kde jsme skončili“** a poznámky modulu.

## Kde jsme skončili

Stav k 9. 12. 2026:

- Pracovní větev je `claude/elegant-clarke-vl5n7d`. Uživatel z ní nasazuje a do `main` zatím
  sloučená není (přes 20 commitů navíc). Na `main` jsou navíc jen nahrané podklady:
  - `Chart.csv`, vzorek exportu svíček z ATAS;
  - `Hindsight – zadání modulu.docx`.
- Poslední práce (bezpečnostní audit, 9. 12. 2026). Uživatel: „Udělej bezpečnostní audit …
  prověřit bezpečnost trading desku“. Prošlo se přihlášení a relace, CSRF, práva správce,
  nahrávání a SVG, PDF a záloha, cTrader, veřejné odkazy (ATAS, tep), SQL, vykreslování v JS
  a Apache. Kritická díra nebyla. Opraveno:
  - směr zóny a nápadu v náhledu server neověřoval a nástěnka ho v „Mapě ceny“ vkládala do HTML
    (`data-tone`). Člen tak mohl sdíleným náhledem podstrčit ostatním HTML (odkaz, přesměrování);
    skripty by zastavila CSP. Teď `enum_value` v `save_plan` a `escapeHtml` ve `static/wall.js`;
  - `ctrader.php?start` jen z aplikace (`Sec-Fetch-Site` same-origin nebo none). Cizí stránka
    jinak mohla založit start a podstrčit návrat s kódem k cizímu účtu (cTrader `state` nevrací);
  - CSP navíc `object-src 'none'; base-uri 'self'`; `file.php` posílá u všech obrázků nosniff
    a CSP se sandboxem;
  - `api.php?action=health` bez přihlášení vrací jen ok, verzi a čas (kontrola databáze
    a podrobnosti jen pro přihlášené);
  - Apache: `-FollowSymLinks`, nosniff a Referrer-Policy i pro statické soubory (v `IfModule
    headers_module`), `bootstrap.php` a `router.php` se z webu nespouští (i ve vestavěném routeru).
  - Testy: `AuditHttpTests` (směr, health, hlavičky), `test_start_from_foreign_page_is_refused`.
    Ověřeno i na lokálním Apachi v kontejneru (`deploy/install.sh`) a v Chromiu přes Apache.
  - Nechané beze změny (nízké riziko, za bránou): `request_is_https` věří X-Forwarded-Proto
    (jen zpřísní cookie), `must_change_secret` hlídá jen klient, `hr.php`/`atas.php` přijmou
    tělo až do `post_max_size`, `install.sh` nezálohuje data před aktualizací (kód data nemění).
- Předtím (nástřel náhledu z ATAS, 22. 11. 2026). Uživatel: „indikátor pro atas X, který
  vyexportuje data a udělá mi nástřel třeba na weekly náhled nebo daily“.
  - Indikátor `static/atas/TradingDeskDraft.cs` (`TradingDeskDraft : Indicator`, bez WPF, kvůli
    ATAS X) ve stejné DLL jako zóny. Výpočty jsou čisté a bez API ATAS v
    `static/atas/TradingDeskProfile.cs` (`TdDraftBuilder`): seance v čase New Yorku přes
    `TimeZoneInfo` (RTH 9:30–16:00, den od 18:00), value area jako ATAS, VWAP, tvar, IB a průměr
    IB, TPO po 30 min (single prints, tails, poor high/low), naked POC, HVN/LVN, overnight.
    Výstup je JSON `td-atas-draft` verze 1. Odeslání: „Odeslat teď“, nebo automaticky po konci
    RTH (týdenní v pátek). Pošle ho jako POST na `atas.php?t=TOKEN` a uloží i soubor do
    `Dokumenty\Trading Desk\ATAS`.
  - Server `lib/atas-draft.php`: `atas_draft_clean` (whitelist), `atas_draft_receive` (jen aktivní
    účet, 60 za hodinu, drží 10 na trh a typ) do tabulky `atas_drafts` v app.sqlite3.
    `atas_draft_plan` převede nástřel na hodnoty formuláře náhledu a vrací `existing_id`.
    API: `atas_drafts`, `atas_draft` (GET/DELETE), `atas_draft_file` (nahraný soubor se neukládá).
  - Záměrně se **nevyplňuje `initial_balance`**: patří ke dni náhledu (krok Otevření). IB minulé
    seance jde jen do poznámky a do levelů IBH/IBL. `weekly_position` (jen v denním náhledu) se
    počítá z Close proti VAH/VAL týdenního náhledu toho týdne, když existuje.
  - Klient `static/atas-draft.js`: tlačítko `#atasDraftOpen` v záhlaví kroku 2 (v liště náhledu
    zalamovalo pole při 1280 a 1600 px), dialog `#atasDraftDialog`. Existující náhled se nepřepíše,
    doplní se jen prázdná pole a chybějící levely a reference. Před zahozením rozpracovaného
    neuloženého náhledu se ptá (`planFormHasOwnContent` porovnává s výchozími hodnotami).
  - Testy: `AtasDraftTests` v `tests/test_atas_http.py` a C# testy v `tests/atas` (syntetický trh
    přes změnu času, fixture `draft-sample.json` čte i Python test). **Se skutečným ATAS ani ATAS
    X to nikdo nezkoušel.**
- Předtím (registrace vypnuté, 15. 11. 2026). Uživatel: „nepůjde kliknout na registraci.
  Jen vyskočí ‚Do platformy se není možné registrovat!‘“.
  - Přihlašovací stránka (`lib/auth-page.php`): záložka Registrace má `data-auth-closed` a otevře
    dialog `#registerClosed` (`static/auth.js`); formulář `#registerForm` se vůbec nevykreslí.
  - Server: `registration_enabled()` v `lib/accounts.php` = `getenv('TRADING_REGISTRATION') === '1'`;
    bez ní `perform_registration` vrátí 403 s `REGISTRATION_CLOSED_MESSAGE` a `registration_open()`
    je vždy false. Správa (`index.php`) místo přepínače ukáže „Registrace vypnuté“.
  - Testy: společný `Server` v `tests/test_accounts_http.py` registrace zapíná (zakládají jimi
    členy), `RegistrationClosedTests` ověří vypnutý stav bez proměnné. Ostrý server ji nemá.
- Předtím (Trading mode a tep, 13. 10. 2026). Uživatel: „připojit Apple Watch kvůli
  tepu … nahoře ‚ON trading mode‘ … prvně by se spustil rychlý test a po celou dobu by to
  sledovalo tep … zpětně vyhodnocovat, jaký výkyv způsobuje chyby, a kdy je čas na dechové
  cvičení“; „mám Apple Watch, obchoduji na Windows a v prohlížeči … zpětné i živé, upozorňovat
  až po 15 obchodech, do té doby se to učilo“.
  - Webová stránka se k HealthKitu nedostane a Watch tep jako BLE snímač samy nevysílají. Proto
    dvě cesty: **živě** standardní Bluetooth snímač (služba 0x180D, Web Bluetooth v Chrome/Edge;
    hrudní pás, nebo aplikace v iPhonu, která tep z Watch přeposílá jako snímač) a **zpětně**
    Zkratka v iPhonu, která po cvičení na hodinkách pošle vzorky ze Zdraví na `hr.php?t=TOKEN`.
  - `lib/heart.php`: deník `hr_sessions`, `hr_samples` (po 5 s, `b10` = tep × 10, `r10` = RMSSD
    × 10, WITHOUT ROWID), `hr_alerts`, `hr_link` (token a klíčový pár, base64). V app.sqlite3
    `hr_links` (otisk tokenu, veřejný klíč) a `hr_inbox`: `hr.php` vzorky ověří a **zapečetí**
    `sodium_crypto_box_seal` veřejným klíčem člena; rozbalí je až deník (`heart_import_inbox`
    při `heart_state`). Úseky vzorků (mezera nad 20 min) se přiřadí k překrývající se seanci,
    jinak vznikne seance „Apple Watch“.
  - Klid: medián z klidového měření (≥ 6 vzorků), jinak 10. percentil seance. Model
    (`heart_model`): obchody s `entry_ts` a vyplněným Dodržen plán nebo Hodnocením, tep 2 min
    před vstupem proti klidu; chyba = `followed_plan = 0 OR execution_rating >= 4`. Po 15
    obchodech hledá hranici s největším rozdílem chybovosti (střed mezi sousedními hodnotami),
    Fisherův test → strength strong/medium/weak/none; bez souvislosti 80. percentil odchylek.
  - Pozor: PDO posílá parametry do SQLite jako text. Ve výrazu (`started_ts - ?`) se pak číslo
    porovnává s textem a podmínka tiše nevyjde. Porovnávej přímo sloupec s parametrem.
  - Klient: `static/heartrate.js` (čtení 0x2A37, RMSSD, průměry po 5 s, `detectAlert`: high 90 s,
    spike za 30 s, hrv; klid 10 min; test `tests/test_heartrate.js`) a `static/trading-mode.js`
    (přepínač `#tmToggle`, průvodce `#tmStartDialog`, panel, `#tmAlert`, souhrn s SVG grafem,
    Psychika `#heartBlock`, dialog Apple Watch). `app.js` posílá události `td:psych-done`
    a `td:view` a volá `bindTradingMode()`.
  - Barvy grafu validátorem dataviz: čára tepu `--series-2`, chybné obchody `--red` ✕, ostatní
    neutrální ○, klid a hranice čárkovaně s popiskem.
  - **Se skutečnými hodinkami ani pásem to nikdo nezkoušel.** Ověřeno HTTP testy
    (`tests/test_heart_http.py`), Node testem a průchodem v Chromiu s náhradním
    `navigator.bluetooth` (addInitScript, zprávy 0x2A37 s R-R), `window.TD_HEART_TEST`
    zkrátí klid a okna. Aktualizace šifrovaného deníku ze starší verze: export beze změny.
- Předtím (odkaz pro ATAS, 4. 10. 2026):
  - v náhledu Sdílet → **Odkaz pro ATAS** (`static/atas-link.js`, `#atasDialog`). Veřejný
    `atas.php?t=TOKEN` (text, `&format=json`) vrací snímek zón posledního denního náhledu
    trhu: zóny dne, platné starší (open/do data) a volitelně týdenní (`lib/atas.php`);
  - snímek je v `app.sqlite3` (`atas_feeds`, otisk tokenu), token v deníku (`atas_links`).
    Obnoví se po uložení/smazání náhledu a zóny v Hindsightu (`atas_refresh_feeds`);
  - indikátor `static/atas/TradingDeskZones.cs` + `.csproj` (net8.0-windows i net10.0-windows,
    UseWPF jako v ukázkách ATAS). API podle github.com/AtasPlatform/Indicators. **Se skutečným
    ATAS nikdo nezkoušel.** Ověřeno jen překladem a během proti náhradním třídám API (.NET SDK
    se dá stáhnout do `$S` přes dotnet-install.sh, reálné DLL ATAS tu nejsou).
- Předtím (Hindsight, 3. 10. 2026): svíčky nahrává jen **správce dat grafu**,
  ne každý správce (uživatel chtěl „ať mohu importovat pouze já“). Výchozí je první
  správce instalace, změna jen příkazem `bin/hindsight-keeper.php` na serveru. Info ve
  Správě (`#marketKeeperInfo`), testy `HindsightKeeperTests`.
- Předtím (osobnost a dýchání v Psychice, 3. 10. 2026):
  - `lib/personality.php`: Big Five z IPIP (50 výroků, veřejná doména, náš překlad, bez norem)
    a talenty CliftonStrengths (jen pořadí z reportu uživatele, 34 talentů s naším výkladem pro
    trading; Gallupovy texty v repu nejsou a být nesmí). Tabulka `psych_personality` (id = 1).
    Z obojího nejvýš 3 oblasti zaměření (8 dimenzí profilu + stimulation, conviction,
    anticipation, social, hesitation) a doporučení rytmu a kulisy;
  - rychlý test (`psych_questions`, `evaluate_psych`): oblasti z osobnosti mají váhu 1,25,
    až 2 vlastní otázky, cílených otázek celkem max. 3, profil má přednost; osobnost sama
    den na oranžovou neshodí. Otázky mají `source` a `reason`;
  - dýchání: `static/breathing.js` (časování je čistá funkce, `tests/test_breathing.js`),
    kruh, odpočet, pauza, nabídka po rychlém testu. Vzorce 4–8 a box 5–5–5–5 v pořadí
    výdech, zadržení, nádech, zadržení (tak to uživatel chtěl);
  - zvuk: `static/soundscapes.js`, pět kulis generovaných ve Web Audio (žádné soubory ani
    licence), synchronizované s dechem, hlasitosti srovnané offline na zhruba −27 dB RMS;
  - ukládá se jen to, co uživatel v nastavení dýchání sám změní, zbytek sleduje doporučení.
  - Uživatel poslal svůj report Gallup. Je to osobní dokument: do repa nepatří on ani jeho
    obsah (pořadí talentů), ani v testech a příkladech.
- Předtím (Obchodní plán a redesign PDF, 3. 10. 2026):
  - nový modul **Obchodní plán** (`lib/tradeplan.php`, `static/tradeplan.js`, pohled `#view-tradeplan`):
    jeden plán s verzemi v tabulce `trading_plans` (data jako JSON, čištění whitelistem
    `tradeplan_normalize`). Deset kroků: cíle, trhy a čas (okna v pražském čase), účty a risk,
    bias, zóny, strategie, den tradera, psychika, review, závazek. „Vložit návrh“ doplní jen
    prázdná pole (`tradeplan_template`, účty a strategie bere z deníku). Archivní verze jsou
    jen pro čtení, smazat jde jen archiv;
  - PDF plánu: `export_trading_plan.py` (A4 na výšku), `pdf.php?trading_plan=ID`;
  - PDF náhledu přepsané do vzhledu aplikace (`export_plan.py`, A4 na šířku): titulní pás,
    mapa ceny s očíslovanými zónami, karty zón. Sdílené prvky obou PDF jsou v `pdf_kit.py`,
    písma Fraunces a Manrope (OFL) v `lib/fonts`, záloha DejaVu;
  - ověřeno s reportlab 3.6.12, 4.1.0 a 5.0.1 (Ubuntu 22.04 má 3.6.8, ta umí ROUNDEDCORNERS
    i linearGradient), aktualizace starého deníku bez ztráty dat a PDF pod www-data na Apachi.
- Předtím (napojení na cTrader, 3. 10. 2026):
  - cTrader Open API jen pro čtení (scope `accounts`). Správce vloží Client ID, Secret a adresu
    pro návrat ve Správě, každý člen si napojí svoje účty v Účtech a auditu (`ctrader.php`, OAuth).
  - Synchronizace stáhne zůstatek, pozice, deals, příkazy (kvůli SL) a pohyby na účtu a zapíše
    uzavřené pozice jako obchody. Money audit napojeného účtu bere zůstatek z cTraderu, při
    termínu sám, bez screenshotu.
  - **Proti skutečnému cTraderu to ještě nikdo nezkoušel.** Testy běží proti simulaci
    (`tests/ctrader_mock.py`). Uživatel musí zaregistrovat aplikaci na openapi.ctrader.com
    (Spotware ji schvaluje) a vyzkoušet demo účet. Nejisté body: jestli cTrader vrací `state`
    (ověřuje se i bez něj, cookie), výčty a int64 v JSON (text i číslo), sémantika komise
    (čistý výsledek se bere z rozdílu verzí zůstatku, vzorec je jen záloha).
- Předtím (Strategie, 2. 10. 2026):
  - SVG obrázky strategií (`lib/svg.php`: whitelist prvků a atributů, bez entit, `file.php`
    vydává SVG se sandbox CSP). SVG jde jen ke strategii, ne k náhledu, obchodu ani auditu;
  - pravý sloupec „Moje strategie“ v záložce Strategie: „+ Přidat strategii“, karty s náhledem
    (`cover_id` = první obrázek), rychlý náhled `#strategyPreview`;
  - oprava: skryté `id` přežilo `form.reset()`, takže „Přidat obchod/strategii“ po otevření
    jiného záznamu ukládalo přes něj. Nový náhled zase přebíral DiNapoli vzory. Pozor na to
    u každého formuláře se skrytým polem.
- Předtím (Hindsight):
  - import velkého exportu z ATAS bez pádu serveru (`f96ed9e`); uživatel potvrdil, že funguje;
  - klik na pás seancí přiblíží, další klik vrátí zobrazení (`6cb4b69`).
- **Projekty jsou rozdělené do tří repozitářů** (1. 10. 2026). Odměny odsud zmizely i s původní
  aplikací `hodnoceni-operatoru.html`, jejich historie je v nových repozitářích.
- Od uživatele se čeká:
  - vzorek exportu obchodů z ATAS (futures) pro import do deníku a Hindsightu;
  - registrace aplikace cTrader a první test s demo účtem;
  - zpětná vazba na obchodní plán (struktura a vzorový návrh) a na nový vzhled PDF;
  - zpětná vazba na kulisy (poslech) a výklad talentů pro trading;
  - první test indikátoru v ATAS (sestavení, zobrazení zón, upozornění) a nástřelu náhledu
    v ATAS X (hodnoty proti grafu, odeslání přes odkaz, soubor);
  - rozhodnutí k FlashAlpha (GEX levely pro ES): Free tarif ES neumí, Basic dá SPX (přepočet
    přes zadanou cenu ES), Growth i ES=F. Bez odpovědi nezačínat.
  - Trading mode s Apple Watch: Zkratka podle návodu v aplikaci a případně aplikace, která tep
    z hodinek vysílá jako Bluetooth snímač (ověřit, že ji Chrome na Windows najde).

## Začátek nové session

1. `git status`, `git log --oneline -5` a kontrola větve. Když aktuální větev nemá commity
   výše (např. vznikla z `main`), stáhni `origin/claude/elegant-clarke-vl5n7d` a navaž na ni.
   Když si nejsi jistý, na kterou větev navázat, zeptej se uživatele.
2. Přečti poznámky modulu, na kterém se bude pracovat.
3. Před změnami spusť testy modulu. Máš tak výchozí stav a víš, že prostředí funguje.

## Uživatel a pravidla spolupráce

- Komunikace **česky**, věcně. UI texty a komentáře v kódu jsou česky.
- Uživatel nasazuje sám podle přesných příkazů. Na konci práce vždy napiš:
  - co se změnilo a výsledek testů;
  - přesný příkaz pro server (viz Nasazení);
  - že je potřeba Ctrl+Shift+R.
- **Nikdy se nepřipojuj na server uživatele.** Do repa nedávej IP ani adresu serveru, ani
  žádná data. **Repozitář je veřejný.**
- Aplikace běží jen za HTTPS, Apache ho obsluhuje přímo.
- Opatrně, ať nic nerozbiješ. **Nepushuj neotestovaný kód** a v prohlížeči ověř i vzhled
  (screenshot). **Při aktualizaci se nesmí ztratit data.**
- Do commitů, PR, kódu ani dokumentace nepiš identifikátor modelu. Patičku commitu
  (Co-Authored-By, Claude-Session) ber z pokynů aktuální session.
- Commit message česky: `Modul: co se změnilo`, v těle proč a odrážky.
- PR otevírej jen na výslovné přání uživatele.

## Nasazení (dělá uživatel)

Server je Ubuntu s Apachem a mod_php. Klon repa je v `/root/trading_desk` a uživatel stahuje
přímo pracovní větev:

```bash
# Trading Desk (včetně Hindsightu)
cd /root/trading_desk && git pull origin claude/elegant-clarke-vl5n7d && sudo bash deploy/install.sh
```

Když pracuješ v jiné větvi, dej uživateli příkaz s jejím názvem, nebo navrhni sloučení do `main`.

- Kód na serveru: `/var/www/trading-journal`, data: `/var/lib/trading-journal`.
- Apache conf: `deploy/apache-trading.conf` → `/etc/apache2/conf-available/trading-journal.conf`.
- Odměny mají vlastní instalace ve svých repozitářích. Instalace Trading Desku se jich nedotýká.
- Instalace kopíruje kód rsyncem s výjimkami. Dokumentace, testy, `deploy/`, `.git`,
  podklady (`*.csv`, `*.docx`) a `CLAUDE.md` se na web nedostanou. Hlídají to testy a Apache i vestavěný router navíc odmítají `.md`, `.py`,
  `.sqlite3` a podobné soubory.
- PHP limity nastavuje Apache conf, protože mod_php nečte `.user.ini`. Trading Desk má
  upload 100M a post 128M (kvůli importu z ATAS), screenshoty drží aplikace na 20 MB.

## Mapa repozitáře

**Trading Desk:** PHP 8 + SQLite. Deník obchodů a denní příprava pro Market a Volume Profile.

- `index.php`: hlavní stránka deníku. Bez relace ukáže přihlášení (`lib/auth-page.php`).
- `bootstrap.php`: jádro. Schéma deníku, validace, náhledy, obchody, strategie, psychika,
  audit. `APP_VERSION`, `MAX_UPLOAD_BYTES`.
- `api.php`: JSON API (`?action=…`).
  - Obsahuje fatal handler: vrátí JSON 500 s českou hláškou.
  - Zápisy hlídá kontrola původu (Sec-Fetch-Site/Origin, `bootstrap.php`).
- `lib/accounts.php`: účty, relace a úložiště deníků.
  - `app.sqlite3` je sdílená: uživatelé, relace, nástěnka.
  - Každý uživatel má vlastní `users/<id>/` s vlastní SQLite a screenshoty.
- `lib/vault.php`: šifrované deníky (libsodium, XChaCha20-Poly1305). DEK je zabalený
  přístupovým klíčem a po přihlášení i tokenem relace.
- `lib/wall.php`: nástěnka. Sdílí se snímek, ne živý odkaz.
- `lib/workspace.php`: prostředí na míru (metodika, prvky, vlastní pole, trhy, moduly).
- `lib/svg.php`: čištění SVG obrázků strategií před uložením.
- cTrader:
  - `lib/ctrader.php`: nastavení aplikace, OAuth (token, obnova), klient WebSocketu s JSON
    zprávami (port 5036), čísla zpráv podle proto souborů Spotware;
  - `lib/broker.php`: tabulky `broker_*` v deníku, propojení s účtem, synchronizace, import
    pozic do `trades` (`external_ref`), automatický audit, oprava očekávaného zůstatku
    (`broker_balance_adjustment`);
  - `ctrader.php`: start přihlášení a návrat (cookie `td_ctrader` svázaná s členem);
  - `static/broker.js`: panel v Účtech a auditu a karta ve Správě;
  - `TRADING_CTRADER_SOCKET`, `_TOKEN_URL`, `_AUTH_URL` přesměrují spojení (jen testy).
- `lib/hindsight.php`, `hindsight.php`, `static/hindsight/`: Hindsight (viz jeho CLAUDE.md).
- `static/app.js`: hlavní klient.
  - Vedle něj: `auth.js`, `members.js`, `settings.js`, `wall.js`, `dinapoli.js`,
    `tradingview-export.js`, `theme.js`, `styles.css`.
- PDF přes Python reportlab (`/usr/bin/python3`, jinak `TRADING_PYTHON`):
  - `pdf.php`: `?id=` náhled, `?trading_plan=` obchodní plán; obrázky dešifruje do dočasných souborů;
  - `export_plan.py` (náhled), `export_trading_plan.py` (plán), `pdf_kit.py` (písma, paleta,
    karty, tabulky, titulní pás, záhlaví a zápatí s „Strana X / Y“);
  - `lib/fonts/`: statické řezy Fraunces a Manrope z variabilních písem (fontTools instancer).
    Znaky mimo písmo (☐ ● ✓ →) v PDF nepoužívej, kreslí se jako prvky.
- `lib/tradeplan.php` + `static/tradeplan.js`: Obchodní plán (číselníky `TP_*`, verze, návrh).
- Psychika:
  - vstupní profil, rychlý test a kalibrace jsou v `bootstrap.php` (`psych_*`);
  - `lib/personality.php` + `static/personality.js`: osobnost (Big Five, talenty), oblasti zaměření;
  - `static/breathing.js` (dechové cvičení) a `static/soundscapes.js` (kulisy, `TDSound`).
- Odkaz pro ATAS: `lib/atas.php`, veřejný `atas.php` (GET zóny, POST nástřel), `static/atas-link.js`,
  indikátory ve `static/atas/` (C#, jedna DLL, sestavuje si ji uživatel proti své instalaci ATAS):
  - `TradingDeskZones.cs`: zóny z náhledu;
  - `TradingDeskDraft.cs` + `TradingDeskProfile.cs`: nástřel náhledu, na serveru
    `lib/atas-draft.php`, v aplikaci `static/atas-draft.js`.
- Trading mode a tep: `lib/heart.php`, veřejný příjem ze Zkratky `hr.php`, `static/heartrate.js`
  (výpočty a Web Bluetooth), `static/trading-mode.js` (rozhraní).
- Ostatní PHP:
  - `backup.php`: ZIP záloha deníku;
  - `file.php`: obrázky a screenshoty;
  - `bin/setup-token.php`: kód prvního správce;
  - `bin/hindsight-keeper.php`: kdo smí nahrávat svíčky do Hindsightu.
- `router.php`: router pro `php -S`, zavírá neveřejné cesty jako Apache.
  - Jiné způsoby spuštění: `start-*.bat/.command` a `.devcontainer/` (Codespaces).
- `tests/`: Python HTTP testy (spouští vlastní `php -S`), Node testy (`*.js`) a C# testy
  indikátorů pro ATAS v `tests/atas` (náhradní třídy API v `AtasStubs.cs`).

**Ostatní:** `trading-desk-v16.zip` je původní nahraná verze. Nic se z ní nenasazuje.

## Vývoj a testy v cloudové session

Kontejner má předinstalované PHP 8.4 CLI (sqlite3, mbstring), Node 22 a Playwright s Chromiem.
Apache předinstalovaný není. Nainstaluje ho `sudo bash deploy/install.sh`, ale jen kvůli testům
aktualizace na lokálním Apachi v kontejneru. **Nikdy ne na ostrém serveru.**

```bash
# Trading Desk: 151 testů, asi minuta a půl (1 skip bez pypdf)
python3 -m unittest discover -s tests
for f in tests/*.js; do node "$f"; done
php -l api.php            # a další změněné PHP soubory

# Indikátory pro ATAS (C#), z kořene repa; .NET SDK se stáhne do $S (viz níže)
DOTNET_ROOT=$S/dotnet $S/dotnet/dotnet build tests/atas -o $S/atasbuild
DOTNET_ROOT=$S/dotnet $S/dotnet/dotnet $S/atasbuild/TradingDeskAtas.Tests.dll   # --update-fixture přepíše draft-sample.json
```

- .NET SDK: `curl -sSL https://dot.net/v1/dotnet-install.sh -o $S/dotnet-install.sh` a
  `bash $S/dotnet-install.sh --channel 10.0 --install-dir $S/dotnet`. Skutečné DLL ATAS tu nejsou,
  testy běží proti `tests/atas/AtasStubs.cs`. Cesty výstupu `.csproj` ověříš bez ATAS přes
  `dotnet msbuild static/atas/TradingDeskZones.csproj -p:Platform=Cross -getProperty:OutputPath`.
- Když systémový Pillow v kontejneru padá na importu (`_imaging`), spouštěj celou sadu přes venv:
  `TRADING_PYTHON=$S/venv/bin/python $S/venv/bin/python -m unittest discover -s tests`.

- Testy spouštěj přes `discover` z kořene repa. `python3 -m unittest tests.x` selže na importu.
- `tests/test_pdf_export.py` potřebuje Python reportlab a Pillow. Když chybí, nainstaluj je přes
  `pip install reportlab pillow`; `pypdf` je volitelné (bez něj se jeden test přeskočí).
- Lokální Trading Desk:
  - Spusť `TRADING_DATA_DIR=$S/data php -S 127.0.0.1:8475 router.php` a pak
    `curl --noproxy '*' http://127.0.0.1:8475/api.php?action=auth_state`. Tím vznikne
    `$S/data/setup-token.txt`.
  - Správce založíš přes `POST api.php?action=setup` s údaji
    `{token, login, display_name, secret_mode:'key'}`.
  - Větší uploady potřebují `php -d upload_max_filesize=100M -d post_max_size=128M -S …`.
- Playwright:
  - `require('playwright')` a `chromium.launch()` bez cesty. Verze Chromia v `/opt/pw-browsers`
    se mezi kontejnery mění (naposledy `chromium-1243/chrome-linux64/chrome`);
  - `playwright install` nespouštěj;
  - CSP aplikace zakazuje inline styly, `page.addStyleTag` neprojde. Plynulý posun obejdeš přes
    `window.scrollTo({ top, behavior: 'instant' })`.
- `$S` = scratchpad session. Pomocné skripty a data drž tam. Kontejner je dočasný, takže co
  se má zachovat, patří do repa (commit a push).
- cTrader v prohlížeči: spusť simulaci (`CtraderMock()` z `tests/ctrader_mock.py`, vypíše
  `env`) a PHP server s těmi proměnnými. Client ID `test-client`, Secret `test-secret`,
  adresa pro návrat `http://127.0.0.1:<port>/ctrader.php`.
- Testy, které ukončují server, musí dočíst odpověď. Jinak zabitý požadavek nechá v `/dev/shm`
  odemčenou kopii šifrovaného deníku a `test_encrypted_journal_is_sealed_on_disk` selže.
- PDF s jinou verzí reportlabu: venv v `$S` a `TRADING_PYTHON=$S/venv/bin/python` pro testy.
  Text z PDF čte `pypdf` (potřebuje i `cffi`); nadpisy jsou v PDF velkými písmeny.
- Zvuk se nedá poslechnout, ale dá se změřit: kulisu vyrenderuj v Chromiu přes
  `OfflineAudioContext` (soundscapes.js funguje i offline) a změř RMS, špičky a skoky mezi
  vzorky. Ukázky pro uživatele: offline render přehrát do `MediaRecorder` (webm/opus).
- Hodiny kontejneru jsou reálné. Testy s daty „v budoucnosti“ můžou změnit autodetekci
  formátu data (Hindsight import).
