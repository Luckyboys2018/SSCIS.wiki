## Úvod
### 1.1 Předmět specifikace
Předmětem specifikace je nový systém sloužící pro potřeby Student Support Centra Fakulty aplikovaných věd Západočeské univerzity v Plzni. 

Systém umožní jednoduše sestavovat měsíční rozpisy služeb centra a evidovat studenty, kteří do centra přijdou. 
Systém bude řešený jako webová aplikace, která nahradí stávající statické webové stránky Student Support Centra. 

### 1.2 Typografické konvence
Dále v textu bude pro Student Support Centrum používána pouze zkratka SSC.

### 1.3 Cílové publikum, návod ke čtení
Tato specifikace popisuje systém jako celek. Nejedná se tedy o dílčí specifikace nějaké části. 
Dokument specifikace požadavků slouží primárně jako dohoda mezi zadavatelem projektu, Doc. Ing. Liborem Vášou, Ph. D., a týmem Lucky boys, který projekt zpracovává. Na základě této specifikace bude systém vyvinut. 
Sekundárně je tento dokument určen garantovi předmětu KIV/ZSWI, kterým je Ing. Roman Mouček Ph. D.

### 1.4 Rozsah projektu
Cílem projektu je vytvořit funkční systém, který bude sloužit jako nástroj pro sestavování služeb SSC. 
V systému budou vymezeny 3 role. Role správce, tutora a studenta. 
Systém bude umět automaticky vygenerovat rozpis služeb tutorů. Tento rozpis bude možné ručně upravit dle požadavků správce. Systém umožní registraci tutorů a manipulaci s jejich databází. V systému bude, mimo jiné, možné sledovat statistiky návštěvnosti SSC za určité období. Prostřednictví systému také půjde rozesílat emailové notifikace uživatelům.

### 1.5 Odkazy
Stávající webové stránky Student Support Centra: http://ssc.fav.zcu.cz/

## 2. Obecný popis
### 2.1 Kontext systému
Součástí systému bude statický obsah stávající webové aplikace SSC. 

![Kontextový diagram](http://www.home.zcu.cz/~hachaf/SSCIS/context_diagram.png)
### 2.2 Funkce produktu
•	správa uživatelských rolí
•	registrace nových tutorů 
•	odeslání notifikací emailem 
•	automatické sestavení rozpisu služeb tutorů (= rozvrhu)
•	automatické zviditelnění rozvrhu po schválení rozvrhu správcem
•	viditelnost rozvrhu i pro nepřihlášené uživatele
•	viditelnost neschválených rozvrhových akcí pouze pro přihlášené uživatele
•	vyplnění dotazníku pro přihlášené uživatele 
•	vyplnění poptávkového formuláře pro kontaktování tutora přihlášeným uživatelem

### 2.3 Třídy uživatelů
•	Správce:
-	spravuje webovou aplikaci 
-	registruje nové správce
-	manipuluje a schvaluje navržený rozpis služeb (= rozvrh)
-	vyvěšuje nová upozornění do aplikace
-	schvaluje nové tutory
-	přistupuje ke statistikám
•	Tutor:
-	určuje si termíny a předměty, které může odučit
-	potvrzuje studentům vlastní extra lekce
•	Student:
-	přistupuje ke schválenému rozvrhu 
-	odesílá poptávku na nějakou z nabízených extra lekcí
-	po skončení každé lekce vyplňuje a odesílá dotazník 

### 2.4 Provozní prostředí
Provozní prostředí aplikace:
•	Server:  Windows Server 2016 Standard
(na virtuální vrstvě s přidělenou operační pamětí 4 GB a 50 GB pevného disku, na stroji s procesorem Intel Xeon E3-12xx (Ivy Bridge). )
•	Typ a verze operačního systému: Microsoft Windows 10
•	Databáze: Oracle 11g XE
•	Zeměpisné umístění uživatelů: Česká republika
Běhové prostředí aplikace:
•	IIS 10 (Internet Information Services)
Požadavky na software aplikace:
•	.NET Framework 4.5.2.
•	ASP.NET MVC v6.1.3
•	Bootstrap (frond-end framework) v3.0.0
•	Knihovna jQuery v1.10.2
•	Knihovna NewtonsoftJson v11.0.1
Výše uvedená prostředí jsou určená pro vývoj aplikace. Zadavatel si po skončení vývoje sjedná licence a podmínky správy systému pro ostrý běh aplikace. 

### 2.5 Omezení návrhu a implementace
Výchozí webovou aplikaci bude možné spustit ve webových prohlížečích Google Chrome, Mozzila Firefox, Microsoft Edge a Opera.

### 2.6 Uživatelská dokumentace
Uživatelská dokumentace bude obsahovat:
•	programátorskou příručku
•	obecný popis, popis jednotlivých částí webové aplikace
•	návod k použití aplikace

### 2.7 Předpoklady a závislosti
Předpokladem pro používání aplikace je operační systém Windows s verzí IIS, která je schopna hostovat .NET aplikace (.NET ve verzi 4.5).

## 3. Funkce systému
Systém slouží pro jednoduché sestavování rozpisu služeb a evidenci studentů ve Student Support Centru. 
V systému je možné evidovat zpětnou vazbu doučovaných studentů a sledovat statistiky návštěvnosti.
Systém rozlišuje 3 různé role přihlášených uživatelů a nepřihlášené uživatele. Každému typu uživatelů přísluší různé případy užití.
Jednotlivé případy užití systému jsou popsány v dokumentu Případy užití.

![Diagram případů užití](http://www.home.zcu.cz/~hachaf/SSCIS/uc_diagram.png)
 
## 4. Požadavky na vnější rozhraní
### 4.1 Uživatelská rozhraní
…………………………….
### 4.3	Softwarová rozhraní
Aplikace bude poskytovat Web API, které je navrženo tak, aby bylo schopné zpracovat data ze systému WebAuth, popř. data získaná vlastní registrací. 

### 4.4	Komunikační rozhraní
Součástí systému bude služba pro emailové notifikace. 

## 5. Další parametrické (mimofunkční) požadavky
### 5.1 Výkonnostní požadavky
Zatím neomezeno.

### 5.2 Bezpečnostní požadavky
Hesla v databázi budou zašifrována. 
### 5.3	Kvalitativní parametry
Aplikace bude odolná vůči špatným vstupům

## 6. Ostatní požadavky
### 6.1 Dodatek A: Slovníček
* SSC – Student Support Centrum
* IIS – Internet Information Systém
* Web API – aplikační programové rozhraní aplikace
* WebAuth - autentizační systém pro webové stránky a webové aplikace

