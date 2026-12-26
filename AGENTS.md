# Pravidla tohoto projektu

- Nejprve čti IMPLEMENTATION_PROMPT.md a docs/GAME_DESIGN.md. Aktuální kánon má přednost před texty na starém concept artu.
- Adam je jediný hráč. Matyáš je NPC. Babi a děda pouze Příbram, máma a táta Iowa. Romča vypravěč; Klárka součást rodiny.
- Nepřidávej fake rozpoznávání výslovnosti, automatické hlasové pečeti z prostého kliknutí ani předstírané nákupy odměn.
- Zachovej dodanou grafiku a její zdrojové PNG. Nevyměňuj ilustrované scény za emoji nebo obecné dashboardové dlaždice.
- Grafiku lokalizuj živým textem; nevypaluj slova do obrázků. Pro atlasy použij manifest a zkontroluj ořezy.
- Změny dělej v codex/ větvi. Vlastník výslovně schválil veřejný repozitář `sinaglr-eng/adams-dragon-adventures`; GitHub Pages slouží jako cílový web pro iPad. Nevytvářej další cloudové služby bez zadání. Aktuální hratelný obsah ověř podle README.md a aplikace v app/.
- Žádné klíče, dětské nahrávky, tajemství nebo osobní telemetry v git. Základní hra musí fungovat bez mikrofonu.
- Vhodné testy: herní přechody, opakování učiva, idempotence odměn, migrace uloženého postupu, fallback mikrofonu. Neztrácej čas testy kopírujícími statický obsah.

## Práce na změnách

- Při rozporu ověř připomínku podle aktuálního zadání, kódu a chování hry. Rozlišuj plánované výpravy od těch, které lze skutečně spustit. Chybu oprav a vysvětli, co jsi ověřil.
- Při delší práci stručně popiš plán a zhruba jednou za minutu oznam podstatný výsledek nebo změnu postupu. Při čekání bez novinek zprávu vynech.
- Ověř změnu z pohledu hráče. Například po návratu do atlasu a obnovení stránky zkontroluj uložený postup a jednorázové přidělení odměny. Když jeden postup selže, zkus jiný v rámci zadání. Dokonči nezávislé části, popiš překážku a před změnou cíle se zeptej.
- Adam musí pokynu rozumět i bez čtení. Podrobnosti o nastavení a omezeních mikrofonu patří dospělým. Interní poznámky do hry nepřenášej.
- U animací zkontroluj celý pohyb včetně přechodů, pokud ho lze přehrát. Při chůzi má došlápnutá noha zůstat na místě až do odrazu. Pokud jsi viděl jen jednotlivé obrázky, uveď to.
