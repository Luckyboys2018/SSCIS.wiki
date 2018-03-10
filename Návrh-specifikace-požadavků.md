# Návrh specifikace požadavků: Měsíční rozpisy služeb ve Student Support centru
## Účel aplikace: 
Nástroj pro jednoduché sestavování měsíčních služeb Student Support Centra (SSC) a evidenci studentů, kteří do SSC přijdou.

## Povinné požadavky:
Propojení aplikace se systémem Orion.
## Výběr technologie: 
 Volný výběr technologie - .NET, ASP
## Specifikace aplikace: 
### Funkce aplikace: 
- registrace nových tutorů (jméno, příjmení, seznam vyučovaných předmětů, známky z těchto předmětů (volitelné))
- odeslání notifikace emailem správci ve chvíli obdržení nové registrace
- odeslání notifikace emailem tutorovi ve chvíli schválení jeho registrace správcem
- automatické navržení rozvrhu 
(specifikace podmínek rozvrhu: nekonfliktnost, rovnoměrné rozložení předmětů během týdne, co největší pokrytí rozvrhu, s ohledem na přednášky z daných předmětů)
- automatické zviditelnění rozvrhu po schválení rozvrhových akcí správcem
- viditelnost rozvrhu i pro nepřihlášené uživatele
- viditelnost neschválených rozvrhových akcí (= extra lekcí) pouze po přihlášení??
- vyplnění dotazníku pro přihlášené uživatele 
(dotazník: vyučovaný předmět, jméno tutora, jméno studenta – automaticky?, datum a čas rozvrhové akce – výběr ze seznamu, téma konzultace, feedback – líbilo/nelíbilo, proč, komentář)
- odeslání notifikace emailem studentovi, který byl na extra lekci, s odkazem na dotazník (vyplněné hodnoty jako jméno, příjmení, datum a čas lekce, jméno tutora) + žádost o jeho vyplnění
- u každé extra lekce – formulář pro kontaktování tutora 
(formulář: jméno – automaticky?, vzkaz)
- odeslání notifikace emailem tutorovi v případě zájmu o jeho extra lekci
(email: Co, kdo, vzkaz, 2 odkazy – souhlasím/nesouhlasím s extra lekcí) -> následná notifikace studenta s odpovědí dotazovaného tutora

### Vymezení rolí: správce, tutor, uživatel

1)	Správce: 
- přístupová práva správce uložena v databázi – není potřeba registrace
- právo na registraci dalších správců
- přístup ke všem nabídkám tutorů
-  možnost manipulace s rozvrhem
- možnost potvrzení rozvrhu
- možnost schválení/zamítnutí tutora
- přístup ke statistikám rozvrhových akcí (odučené hodiny tutorem, schválené extra lekce) – možnost určení sledovaného období pro statistiky
- přístup ke statistikám vyplněných dotazníků a ke statistikám podílu studentů jednotlivých fakult
- možnost zrušení extra lekcí
- možnost vyvěšení upozornění do aplikace
- právo na zrušení členství tutora (přístup k seznamu všech tutorů a možnost jejich vyřazení)

2)	Tutor:
- nutnost registrace do systému
- možnost výběru hodin, které tutor může odučit
- po přihlášení – na hlavní straně aktuální rozvrh a jemu schválené extra lekce (chronologicky seřazené)

3)	Student: 
- registrace není nutná
- nutnost přihlášení do aplikace pouze v případě výběru nějaké extra lekce 
- možnost odeslání dotazu tutorovi v případě zájmu o extra lekci 
(formulář)
- po přihlášení – rozvrh + jemu schválené extra lekce (opět chronologicky seřazené)




