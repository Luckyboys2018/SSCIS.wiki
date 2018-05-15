# 1.	Role: nepřihlášený uživatel
-	aplikace se nachází na webové adrese: http://ourea98.zcu.cz/
## 1.1.	 Popis menu a jednotlivých stránek
### 1.1.1.	Domů
o	Na této stránce naleznete obecné informace o projektu Student Support Centrum (SSC), nejnovější aktualitu a rozvrh pravidelných hodin

### 1.1.2.	Novinky
o	Na této stránce naleznete publikované novinky. Novinky jsou chronologicky seřazené (od nejnovější po nejstarší).

### 1.1.3.	Chci pomáhat
o	Na této stránce naleznete základní informace o možnostech tutorství v rámci SSC.
o	Po přihlášení se zde také zobrazí formulář pro odeslání žádosti o tutorství.

### 1.1.4.	Potřebuji pomoct
o	Na této stránce informace o fungování doučování (= průběhu lekcí) v SSC.
o	Je zde také uveden rozvrh pravidelných hodin (stejný jako na stránce Domů).

### 1.1.5.	Kontakt
o	Na této stránce naleznete kontaktní informace na osoby zodpovědné za fungování SSC.
o	Je zde také zobrazena mapa s vyznačeným místem, na kterém najdete SSC.

## 1.2.	 Rozvrh pravidelných hodin
-	Rozvrh naleznete na stránce Domů a na stránce Potřebuji pomoct.
-	V rozvrhu naleznete u každé lekce její datum, čas konání, vyučovaný předmět a tutora lekce.
-	Byla-li lekce zrušena, řádka tabulky příslušné lekce je červeně zvýrazněná a je u ní vyplněna poznámka ke zrušení.

## 1.3.	 Přihlašování
-	Přihlašování do systému probíhá přes WebAuth (podobně jako přihlašování do jiných systémů ZČU). 
-	Do systému se tedy přihlásíte pomocí svého orion účtu.
-	Pro přihlášení klikněte na tlačítko Přihlásit se, které se nachází po pravé straně v menu.
 
# 2.	Role: přihlášený uživatel
## 2.1.	 Popis menu
-	Menu pro přihlášené uživatele je stejné jako pro nepřihlášené uživatele. Přibyla pouze položka Uživatelský profil.

### 2.1.1.	Uživatelský profil
o	Na stránce Uživatelský profil naleznete informace o svém účtu, tj. váš login, datum vytvoření a vaši roli.  Máte-li v databázi systému vaše jméno, příjmení a studentské číslo, uvidíte ve svém uživatelském profilu i tyto údaje.

 
## 2.2.	 Žádost o tutorství
-	Žádost o tutorství naleznete na stránce Chci pomáhat.
-	Do žádosti vyplňte absolvované předměty, které spadají pod vyučované předměty SSC. Volitelně můžete zadat i známky získané z těchto předmětů.
-	Absolvované předměty i známky vyberte ze seznamů ve formuláři. 
-	Pro přidání předmětu stiskněte tlačítko Přidat předmět.
-	Na závěr žádost odešlete stisknutím tlačítka Odeslat.
 
# 3.	Role: tutor
## 3.1.	 Popis menu
-	Do menu tutora přibyly 3 nové položky, jinak se menu nezměnilo.

### 3.1.1.	Vypsat lekci
o	Na této stránce naleznete formulář pro výpis nové lekce.

### 3.1.2.	Seznam lekcí
o	Na této stránce naleznete seznam všech schválených, zamítnutých a zrušených lekcí.
o	Chcete-li si zobrazit detail lekce, stiskněte tlačítko Detail, které se nachází vpravo od vybrané lekce v seznamu lekcí.
o	Na stránce pro detail lekce naleznete tlačítko pro vygenerování QR kódu a odkazu pro přístup k formuláři zpětné vazby. 

### 3.1.3.	Moje lekce
o	Na této stránce naleznete seznam všech vašich schválených, zamítnutých a zrušených lekcí
.
 
## 3.2.	 Výpis lekce
-	Pro vypsání lekce vyplňte a odešlete formulář, který naleznete na stránce Výpis lekce.
-	Vyplňte datum lekce, čas začátku a konce lekce a vyučovaný předmět (pokud vám bylo přiděleno více nadřazených předmětů).
-	Tutor je automaticky vyplněn.
-	Na závěr odešlete formulář stisknutím tlačítka odeslat.
-	Po odeslání formuláře budete přesměrování na stránku Moje lekce, kde se zobrazím i vámi právě vytvořená lekce.
 
# 4.	Role: správce
## 4.1.	 Popis menu
### 4.1.1.	Domů
o	Viz menu 1. Role: nepřihlášený uživatel.
### 4.1.2.	Novinky
o	Na této stránce naleznete publikované novinky. 
o	Každou novinku zde můžete upravit (tlačítko Upravit), smazat (tlačítko Smazat).
o	Na této stránce můžete novinku také vytvořit. K vytvoření novinky stiskněte tlačítko Vytvořit novinku, které naleznete nahoře na stránce (pod názvem stránky – Novinky).

### 4.1.3.	Seznam lekcí
o	Na této stránce naleznete seznam všech lekcí.
o	Lekce zde můžete schválit, zrušit či se podívat na detail lekce a zmíněné operace provést až na stránce Detail.

### 4.1.4.	Systémové parametry
o	Na této stránce naleznete systémové parametry aplikace.
o	Parametr WEB_AUTH_ON značí, zda je zapnuté přihlašování do aplikace pomocí WebAuth. Pro vývoj a testování je dobré tomuto parametru nastavit hodnotu 0. Aplikace pak bude používat vlastní databázi uživatelů a k přihlášení bude potřeba pouze login uživatele.

### 4.1.5.	Správa předmětů
o	Na této stránce naleznete seznam všech předmětů.
o	Předměty jsou vnitřně rozdělené na dvě skupiny: 
	nadřazené předměty: předměty vyučované v SSC (INF, MECH, MAT) 
	podřízené předměty: reálné předměty vyučované na ZČU (M1, PPA1, …)
o	Předměty zde můžete upravovat, mazat či si zobrazit detail předmětu.
 
### 4.1.6.	Žádosti tutorů
o	Na této stránce naleznete seznam žádostí o tutorství. 
o	Žádosti jsou chronologicky seřazené (od nejnovější po nejstarší).
o	U každé přihlášky je vidět datum přihlášky a login uživatele.
o	Stisknutím tlačítka Detail si zobrazíte stránku s detailem žádosti, na které pak danou žádost můžete schválit, či zamítnout.

### 4.1.7.	Statistiky
o	Na této stránce naleznete odkaz, který vás přesměruje na stránku, kde si můžete zobrazit všechny Feedbacky (zpětné vazby) za určité období.

### 4.1.8.	Uživatelé
o	Na této stránce naleznete výpis uživatelů. 
o	U každého uživatele si můžete zobrazit jeho detail (tlačítko Detail), anebo mu upravit jeho osobní údaje uložené ve vnitřní databázi systému (tlačítko Upravit). 
o	Uživatele můžete i smazat (tlačítko Smazat). Je-li zapnuté přihlašování přes WebAuth, uživatel se ale do systému bude moci přihlásit znovu. Automaticky se poté opětovně objeví v databázi.
 
## 4.2.	  Schvalování tutorů
-	Schvalování tutorů probíhá na stránce Žádosti tutorů.
-	Pro schválení tutora si stisknutím tlačítka Detail zobrazte detail jeho žádosti o tutorství.
-	Pod detailem jeho žádosti se nacházejí dvě tlačítka – tlačítko pro schválení a tlačítko pro zamítnutí tutora.
-	Chcete-li tutora schválit, stiskněte tlačítko Schválit. Chcete-li ho zamítnout, stiskněte tlačítko Zamítnout.

## 4.3.	 Schvalování lekcí
-	Schvalování lekcí probíhá na stránce Seznam lekcí.
-	V seznamu lekcí můžete vybranou lekci schválit přímo stisknutím tlačítka Schválit, které se nachází vpravo od vybrané žádosti. 
-	Chcete-li lekci zrušit, opět můžete stisknout přímo tlačítko Zrušit nacházející se také vpravo od vybrané lekce. Po stisknutí tlačítka budete přesměrováni na stránku Zrušení lekce. Pro zrušení lekce je nutné vyplnit pole Poznámka ke zrušení lekce, které se nachází ve formuláři na stránce Zrušení lekce.
-	Chcete-li si zobrazit detail lekce, stiskněte tlačítko Detail, které se nachází také vpravo od vybrané lekce v seznamu lekcí.
-	Na stránce pro detail lekce naleznete tlačítko pro vygenerování QR kódu a odkazu pro přístup k formuláři zpětné vazby. 

## 4.4.	Feedback
-	Na stránku Generování zpětných vazeb se dostanete kliknutím na odkaz Feedback, který naleznete na stránce Statistiky.
-	Ve formuláři pro generování vyplňte časový interval, od kdy do kdy chcete zpracovat zpětné vazby.
-	Chcete-li si zpětné vazby pouze zobrazit, stiskněte tlačítko Zobrazit.
-	Chcete-li si zpětné vazby exportovat do souboru .csv, stiskněte na tlačítko Generovat.
-	Obě zmíněná tlačítka se nacházejí pod poli pro výběr časového úseku.


