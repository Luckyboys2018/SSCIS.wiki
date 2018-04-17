**Testování Informačního systému pro Student Support Centra bude rozděleno do několika kategorií dle způsobu testování:**
## 1.	Testování pomocí Unit testů
Důležité části implementace budou testovány pomocí Unit testů. 

### 1.1 Ověření funkčnosti pomocných tříd projektu
Unit testy budou vytvořeny pro následující třídy:
- SessionHashGenerator s metodou GenerateHash()
- SSCISSessionManager s metodami SessionDestroy(), VerifySession(), VerifySession2()

### 1.2 Generování statistik
Pomocí Unit testů bude testováno také generování statistik. 
Přehled testovaných tříd bude možné sepsat až po dokončení implementace toho případu užití.

### 1.3 Testování Controlleru
Controller se pomocí Unit testů testovat nebude. Vytvoření patřičných testů by bylo časově nad rámec rozsahu projektu. Testování Controlleru tak bude vyřešeno buď pomocí automatizovaných, nebo ručních testů. Obojí bude možné provést až v hotové aplikaci.

## 2.	Testování hlavního toku dle scénáře (Happy day scenario)
Pro každý případ užití bude vytvořen scénář hlavního toku, který může následně sloužit jako manuál, jak aplikaci správně používat.

Tyto scénáře budou vytvořeny pomocí testovacího softwaru TestLink v. 1.9.13.

## 3.	Manuální testování alternativního toku 
Alternativní tok bude otestován manuálně, tj. tester bude zadávat špatné vstupy do aplikace a bude sledovat chování aplikace. 

## 4.	Testování 3 potenciálními uživateli
Po otestování aplikace členy týmu Lucky boys proběhne testování 3 nezaujatými potenciálními uživateli systému. Půjde o klasické „klikací testy“, kdy se uživatel sám seznámí s aplikací a ověří funkčnost jednotlivých případů užití.
Kromě jiného bude uživatel požádán o zpětnou vazbu z pohledu UX. 
 
## 5.	Testování zadavatelem
Po otestování aplikace Unit testy a po manuálním proklikání aplikace se systém předá k otestování zadavateli. Zadavatel bude mít k dispozici jak soubor Unit testů, tak soubor scénářů pro hlavní tok.
