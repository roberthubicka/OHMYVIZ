# OH!MYVIZ · Doporučení pro další vývoj

14. prosince 2026 · [Web](https://ohmyviz.cz/) · [Veřejný skript v11](https://ohmyviz.cz/app.js?v=11)

## Aktuální zadání studia · jemné doladění designu a UI

**Výchozí podoba zůstává.** Hlavním cílem je rozpoznatelný rukopis OH!MYVIZ. Z níže uvedeného auditu má přednost VIZ-02 spolu s opravou klávesnice VIZ-01. Texty, nové podstránky a změny kontaktní sekce jsou zatím náměty.

### První návrh k porovnání s dnešním webem

1. **Jeden detail z loga.** Řez okrového vykřičníku zopakovat pouze jako značku aktivního filtru. Ponechat kontrast plochy i viditelný fokus. Do renderů neřezat, zachovat pravoúhlé fotografie i standardní kurzor.
2. **Popisek jako výkresový list.** Navázat na Sheet 01 / 01 v patičce. Pod snímkem vlevo název, vpravo stálé číslo listu. Pod názvem drobný kredit v IBM Plex Mono, například „Design MA Studio · 2024“. Číslo ponechat i po filtrování, aktuální pořadí ukazovat zvlášť v detailu. Na telefonu vyzkoušet 12 px místo dnešních 11 px a dlouhé názvy přes dva řádky.
3. **Rytmus galerie.** Porovnat dnešní mozaiku s jediným širším záběrem Golden Hour Terraced Residences přes dva sloupce po první skupině prací. Vedle něj klidný interiér. Zachovat poměry stran a na mobilu pořadí. Plošné střídání formátů odložit, dokud neuvidíme přínos první dvojice.
4. **Ukázka řemesla.** Pokud existuje šedý model a finální render ze stejné kamery, nabídnout u jedné práce přepínač Model / Final. Ověřit i dotykem a klávesnicí. Bez vhodných podkladů tuto funkci vynechat.

Claude navrhl výraznější proměnu mřížky a vlastní písmo. Pro první kolo doporučuji ponechat Barlow Condensed, ladit mezery a porovnat vždy jednu změnu se současnou stránkou. Klíčový test je, zda pozornost stále patří vizualizacím a zda lze bez vysvětlování rozpoznat aktivní filtr a autora návrhu. Šest animací pokrývá interiéry. Pro ukázku pohybu v exteriéru bude potřeba další práce.

---

**Zachovat identitu. Zkrátit cestu k první relevantní práci a od ní k poptávce.** Předpokládáme, že web má oslovit architekty a developery. Poměr poptávek podle cílové skupiny zatím neznáme.

Codex ověřil veřejné HTML, CSS a JavaScript, zobrazení v Chromu na 390 × 844 a 1440 × 900 a ovládání klávesnicí. Claude nezávisle přečetl web a skript a ověřil čtení původně prázdného repozitáře. Při prvním čtení pracoval s textem, později uvedl i náhled 1024 × 768. Neproběhlo měření návštěvnosti, rychlosti na skutečném telefonu ani kontrola interního sestavení webu.

## 1 · První opravy

### VIZ-01 · Klávesnice a detail práce — malý rozsah

**Reprodukce v Chromu.** Otevřít Circular Harmony, Royal Blue. Fokus přejde na Close. Shift+Tab přejde na Sheet 01 / 01 v pozadí. Escape správně vrátí fokus na kartu. Po zavření vede Tab z odkazu Sheet na neviditelné Close. CSS skrývá dialog pomocí opacity a pointer-events, skript při otevření zamkne jen rolování.

Použít nativní dialog se showModal() a close() nebo důsledně řídit inert a fokus. Zahrnout logo mimo kontejner stránky. Při zavření zrušit i čekající přepnutí média po 220 ms. U jediné práce v Commercial skrýt zbytečné šipky.

**Převzetí.** V obou směrech Tab zůstane uvnitř otevřeného dialogu, po zavření vynechá všechny jeho prvky. Ověřit obrázek i video, rychlé Next → Escape, návrat fokusu a posun stránky.

### VIZ-02 · První obrazovka — střední rozsah

Na desktopu začínají snímky přibližně na y = 555 px. První viditelnou řadu tvoří tři interiéry. Na mobilu se filtry zalomí do dvou řad a první práce začíná přibližně na y = 595 px. Při návratu přes logo na #top zůstal první řádek titulku pod pevnou navigací. Ověřit i na fyzickém telefonu a přidat odsazení kotev podle výšky navigace.

**Návrh kompozice.** Zachovat grafitové pozadí, úzké verzálky, okrový vykřičník, technické popisky a výkresovou patičku. Vpravo od titulku nechat volný prostor. Přesunout souřadnice k adrese, zkrátit úvod a zvýraznit jediný odkaz na poptávku. Na mobilu zredukovat metadata na jeden řádek služeb.

| První výběr zleva | Proč |
|---|---|
| Circular Harmony, Royal Blue | Světlý interiér a materiály |
| Golden Hour Terraced Residences | Měřítko rezidenční výstavby pro developera |
| Living Room to Kitchen | Pohyb mezi prostory, se statickým plakátem a značkou Motion |

Použít samostatnou první řadu v CSS Grid. Současné CSS columns plní sloupce shora dolů, takže prosté seřazení dat první řadu nezaručí. Na úzké obrazovce zachovat stejné pořadí. Vybraná díla v dalším výpisu neduplikovat. Při filtrování zobrazit příslušnou množinu ze všech 24 položek.

Animace značky umožňuje přeskočení a respektuje omezení pohybu. Podle časování skriptu skrývá obsah zhruba 3,6 s před postupným odhalením. To je výpočet z kódu, nikoli měření rychlosti webu. Přenést konstrukční animaci do loga a obsah ukázat okamžitě. Při přímém odkazu vynechat scrollTo(0,0).

**Převzetí.** Při 390 × 844 je před posunem vidět alespoň polovina prvního snímku. Při 1440 × 900 jsou patrné všechny tři druhy výstupu. Zkontrolovat šířky 320, 390, 560, 561, 980, 981 a 1440 px, návrat přes logo a odkazy #work a #contact.

### VIZ-03 · Poptávka — malý rozsah

Úvodní „Let’s connect“ je obyčejný text. Contact přejde na kontakt, kde funguje e-mail i možnost kopírování. Claude správně upozornil na chybějící instrukce k zadání. Opakování textu v pohyblivém pásu patří jednomu odkazu. E-mail se v Chromu po dekódování zobrazuje.

**Text pro prototyp**

> Architectural stills and films for architects and developers. Based in Prague.
>
> **Start a project ↗**
>
> Send us your plans or a model, the views or animation you need, and your target date.

V úvodu i u práce nabídnout e-mail s předmětem „Project enquiry — [název práce]“. Zachovat viditelnou adresu a Copy pro uživatele webmailu. Neslibovat lhůtu, cenu ani návrh kamer bez potvrzení studia.

**Převzetí.** Z vybrané práce do dvou kliknutí otevřít koncept se správným předmětem. Bez poštovní aplikace musí jít adresu zkopírovat. Při testování nic neodesílat.

## 2 · Další vývoj po ověření první verze

**VIZ-04 · Sdílení a důvěryhodnost.** Dnes se při otevření detailu URL nezmění. Vygenerovat z jednoho datového zdroje statické odkazy a HTML prvních šesti prací, postupně všech 24. U dvou projektů doplnit zadání, roli OH!MYVIZ, autora architektury a výstupy podle schválených podkladů. Přímý odkaz musí po otevření v nové kartě ukázat správnou práci, Zpět obnovit výběr. Ověřit názvy i bez JS. Prázdná galerie ve zdrojovém HTML sama o sobě nedokazuje problémy s indexací.

**Média.** Pro stejné obrázky se dnes v náhledu i detailu používá jedna URL. Porovnat objem přenosu při studené návštěvě, po odrolování a po otevření videa. Připravit šířky 480, 960 a 1800 px podle rozlišení originálu, srcset a sizes. Zachovat WebP, rozměry a přehrávání podle viditelnosti. U omezeného pohybu ověřit i video otevřené v detailu. Porovnat tři běhy před a po úpravě za stejných podmínek.

**Rozhodnutí o filtrech.** Claude navrhl skrýt Commercial s jedinou prací. Pokud je segment obchodně důležitý, zachovat štítek u snímku a samostatný filtr vrátit po rozšíření nabídky. Animaci evidovat samostatně jako formát, aby šlo časem najít i animované interiéry.

## 3 · Jak vyhodnotit přínos

Před změnou i po ní zadat pěti lidem z cílové skupiny stejný úkol. Najít rezidenční exteriér, sdílet jej kolegovi a zjistit, co poslat pro nacenění. Zapsat úspěch bez nápovědy, čas, první zaváhání a počet kroků. Cíl pro prototyp je alespoň 4 z 5 dokončení. Kliknutí na e-mail hodnotit odděleně od skutečně přijatých relevantních poptávek. Takto malý test slouží k odhalení překážek.

Zatím odložit změnu frameworku, rozsáhlý formulář a kompletní redesign. Před implementací zjistit, kde je zdrojový projekt a jak se nasazuje. Veřejný repozitář byl při první kontrole prázdný.

