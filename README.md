# 🐭 Myší úkolárna

Rodinné úkoly pro 5 myšek (An, Marek, Daník, Naty, Kari): **kdo má co udělat a do kdy.** Funguje na telefonu i na počítači, bez přihlášení. Data jsou sdílená, změny se mezi zařízeními propisují živě.

🔗 https://andostalkova.github.io/mysi-ukolarna/

## První spuštění

1. Otevři odkaz v telefonu a **přidej appku na plochu** (iPhone Safari: Sdílet → Přidat na plochu; Android Chrome: menu ⋮ → Přidat na plochu).
2. Otevři ji z ikony na ploše a vyber svoji myšku. Výběr je napořád (na iPhonu má appka na ploše vlastní paměť, proto se vybírá až tam).
3. Chceš-li upozornění na předané úkoly, povol je tlačítkem v appce (iPhone: jen v appce otevřené z plochy).

## Co appka umí

- **Úkol:** název, kategorie (Dovolená, Tábor, Domácnost… nebo „Další…“), datum, osoba, obchod (DM, Albert, Hotovky.cz… nebo „Další…“), stav, vykřičník, tajné.
- **Přehled:** po termínu, dnes, brzy, později, bez termínu, hotovo. Filtr podle osoby, kategorie i obchodu. Po výběru myšky se ukazují vlastní úkoly, jde přepnout na jinou osobu nebo „Vše“.
- **Úprava a smazání:** tužka a ×.
- **! Vykřičník:** zatím jen vizuální připomenutí.
- **🔒 Tajné:** vidí je jen ten, kdo je zadal (např. dárky). Nedelegují se a nechodí o nich notifikace.
- **👉 Delegovat:** u každého viditelného nehotového netajného úkolu. Výběr myšky, tlačítko Odeslat. Záložka **Předané** ukazuje, co jsem předal(a): „Čeká na splnění“ a „Splněno“. Když si úkol vezme zpět ten, kdo ho předával, předání se zruší.
- **Notifikace:** při předání úkolu někomu dalšímu dorazí „Nový úkol od <kdo>“, název a datum. O tentýž úkol se neupozorní dřív než za 10 minut.
- **Odznak** s počtem mých nehotových úkolů je na ikoně appky přidané na plochu. Přepočítá se při otevření appky.
- **Úkoly z Přehledu 42:** termíny z Přehledu 42 se zakládají samy v kategorii „Přehled 42“ (osoba An, neutrální názvy). Odškrtnutí platí v obou appkách.

## Omezení

- **Tabulka úkolů je otevřená** každému, kdo zná odkaz. Nepiš do ní jména nájemníků, částky, čísla smluv a účtů ani adresy.
- **Tajné úkoly** jsou skryté jen v appce, v databázi vidět jsou. Pro rodinná překvapení to stačí.
- **Myška se po výběru nedá změnit.** Při omylu je nutné smazat data webu v prohlížeči (nebo appku z plochy odebrat a přidat znovu).
- **Notifikace** na iPhonu fungují jen v appce přidané na plochu. Doručení na iPhone ověří jen Andrea s Markem.

## Technické

| | |
|---|---|
| Soubory | `index.html` (celá appka, bez buildu), `manifest.webmanifest` a ikony (appka na ploše, nutné pro push na iPhonu), `sw.js` (služba na pozadí, zobrazuje push), `README.md`, `projekt.MD` |
| SQL a kód funkce | `supabase-predane.sql` (sloupec `delegated_by`), `supabase-push.sql` (tabulky `push_subscriptions`, `push_log`), `supabase-funkce-push.ts` (kód Supabase funkce `push`, tajné klíče v něm nejsou) |
| Hosting | GitHub Pages, repozitář `andostalkova/mysi-ukolarna` (veřejný), větev `main`, kořen |
| Data | Supabase projekt `mysi-ukolarna`, tabulka `tasks` (otevřená, živá synchronizace), veřejný klíč v `index.html` |
| Identita | Zvolená myška je v `localStorage` (`mysi-ukolarna-me`) |

**Nasazení nové verze:** postup je v [pravidla/35-appky.md](../../../pravidla/35-appky.md) (část „Jak nahrát změnu appky na web“). Na telefonu appku po nahrání zavřít a otevřít znovu.

**Push notifikace (architektura, klíče, předání z práce s AI):** [pravidla/35-appky.md](../../../pravidla/35-appky.md), část „Myší úkolárna – push notifikace“.

*Stav k 10. 12. 2026*
