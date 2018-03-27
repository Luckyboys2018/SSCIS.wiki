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
Cílem projektu je vytvořit funkční systém, který bude sloužit jako nástroj pro sestavování služeb SSC. Tento nástroj budou moci kromě správců používat i tutoři, kteří si v něm budou zapisovat služby v SSC, a studenti, kteří budou SSC navštěvovat a kteří v systému najdou aktuální rozpis služeb SSC.
V systému budou tedy vymezeny 3 role. Role správce, tutora a studenta. 
Systém bude umět automaticky vygenerovat rozpis služeb tutorů. Tento rozpis bude možné ručně upravit dle požadavků správce. Systém umožní registraci tutorů. V systému bude možné sledovat statistiky návštěvnosti SSC za určité období. Statistiky bude možné filtrovat podle fakult, podle předmětů a podle tutorů. Prostřednictvím systému také půjde rozesílat emailové notifikace uživatelům. Studenti, kteří budou chtít SSC navštěvovat si budou moci v systému zjistit rozpis služeb SSC, popř. se přihlásit na nějakou extra lekci. Studenti budou v systému vyplňovat dotazníky spokojenosti s výukou SSC. Tyto dotazníky bude následně možné vyexportovat do souboru. 

### 1.5 Odkazy
Stávající webové stránky Student Support Centra: http://ssc.fav.zcu.cz/

## 2. Obecný popis
### 2.1 Kontext systému
Systém nahradí stávající statické webové stránky SSC. Obsah těchto webových stránek se přesune do nového systému.

![Kontextový diagram](http://www.home.zcu.cz/~hachaf/SSCIS/context_diagram_2.png)

### 2.2 Funkce produktu
* správa uživatelských rolí
* možnost pro správce zrušit akceptovanou extra lekci 
* možnost pro správce celý systém extra lekcí vypnout 
* možnost pro správce editovat seznam vyučovaných předmětů
* možnost pro správce editovat seznam absolvovaných předmětů
* možnost notifikace uživatelů emailem 
* možnost automatického sestavení rozpisu služeb tutorů (= rozvrhu)
* možnost pro tutory zapsat si služby v SSC
* možnost pro přihlášené uživatele registrovat se jako tutor
* možnost pro přihlášené uživatele hlásit se na extra lekce
* možnost pro přihlášené uživatele vyplnit zpětnou vazbu na lekci
* možnost pro přihlášené uživatele vyplnit poptávkový formulář pro kontaktování tutora
* možnost pro přihlášené uživatele zjistit, které jeho poptané extra lekce byly akceptovány 

### 2.3 Třídy uživatelů
Správce:
-	spravuje webovou aplikaci 
-	registruje nové správce
-	manipuluje a schvaluje navržený rozpis služeb (= rozvrh)
-	vyvěšuje nová upozornění do aplikace
-	schvaluje nové tutory
-	přistupuje ke statistikám


Tutor:
-	určuje si termíny a předměty, které může odučit
-	potvrzuje studentům vlastní extra lekce

Student:
-	přistupuje ke schválenému rozvrhu 
-	odesílá poptávku na nějakou z nabízených extra lekcí
-	po skončení každé lekce vyplňuje a odesílá dotazník 

### 2.4 Provozní prostředí
Provozní prostředí aplikace:
* Server:  Windows Server 2016 Standard
(na virtuální vrstvě s přidělenou operační pamětí 4 GB a 50 GB pevného disku, na stroji s procesorem Intel Xeon E3-12xx (Ivy Bridge). )
* Typ a verze operačního systému: Microsoft Windows 10
* Databáze: Oracle 11g XE
* Zeměpisné umístění uživatelů: Česká republika

Běhové prostředí aplikace:
* IIS 10 (Internet Information Services)

Požadavky na software aplikace:
* .NET Framework 4.5.2.
* ASP.NET MVC v6.1.3
* Bootstrap (frond-end framework) v3.0.0
* Knihovna jQuery v1.10.2
* Knihovna NewtonsoftJson v11.0.1

Výše uvedená prostředí jsou určená pro vývoj aplikace. Zadavatel si po skončení vývoje sjedná licence a podmínky správy systému s Centrem informatizace a výpočetní techniky na ZČU pro ostrý běh aplikace. 

### 2.5 Omezení návrhu a implementace
Výchozí webovou aplikaci bude možné spustit ve webových prohlížečích Google Chrome 65, FireFox 58, Microsoft Edge 11 a  Microsoft Explorer od verze 10.

### 2.6 Uživatelská dokumentace
Uživatelská dokumentace bude obsahovat:
* programátorskou příručku
* popis webové aplikace
* návod k použití aplikace

### 2.7 Předpoklady a závislosti
Předpokladem pro používání aplikace je operační systém Windows s verzí IIS, která je schopna hostovat .NET aplikace (.NET ve verzi 4.5).

## 3. Funkce systému
Systém slouží pro jednoduché sestavování rozpisu služeb a evidenci studentů ve Student Support Centru. 
V systému je možné evidovat zpětnou vazbu doučovaných studentů a sledovat statistiky návštěvnosti.
Systém rozlišuje 3 různé role přihlášených uživatelů a nepřihlášené uživatele. Každému typu uživatelů přísluší různé případy užití.
Jednotlivé případy užití systému jsou popsány v dokumentu Případy užití.

![Diagram případů užití](http://www.home.zcu.cz/~hachaf/SSCIS/uc_diagram_2.png)
 
## 4. Požadavky na vnější rozhraní
### 4.1 Uživatelská rozhraní
…………………………….
### 4.3	Softwarová rozhraní
Aplikace bude poskytovat Web API, které je navrženo tak, aby bylo schopné zpracovat data ze systému WebAuth, popř. data získaná vlastní registrací. 

### 4.4	Komunikační rozhraní
Součástí systému bude služba pro emailové notifikace. 

## 5. Další parametrické (mimofunkční) požadavky

### 5.1 Bezpečnostní požadavky
Aplikace bude splňovat požadavky nařízení GDPR.
Systém nebude evidovat žádná hesla. 

### 5.2	Kvalitativní parametry
Aplikace bude zabezpečena vůči špatným vstupům. Jestliže uživatel nevyplní povinný údaj či zadá údaj ve špatném formátu, aplikace mu neumožní odeslat data a upozorní ho na špatný vstup.

## 6. Ostatní požadavky
### 6.1 Dodatek A: Slovníček
* SSC – Student Support Centrum
* IIS – Internet Information Systém
* Web API – aplikační programové rozhraní aplikace
* WebAuth - autentizační systém pro webové stránky a webové aplikace
* GDPR - General Data Protection Regulation

### 6.2 Dodatek B: Způsob zanášení změn do Dokumentu specifikace požadavků
Změny v dokumenty mohou být projednávány elektronicky. Obě strany vždy musí poskytnout souhlas se změnami. 


