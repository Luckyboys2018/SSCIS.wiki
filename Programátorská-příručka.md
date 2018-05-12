# 1. Úvod
Tento dokument popisuje zejména strukturu řešení informačního systému SSCIS. Jednotlivé funkčnosti konkrétních prvků jsou popsány za pomoci dokumentačních komentářů přímo ve zdrojovém kódu.
# 2. Použité technologie
* Databáze: Oracle XE 11g
* Back-end: .NET (C#), Entity Framework
* Front-end: HTML5, CSS, jQuery, Razor
# 3. Architektura systému
Řešení aplikace se skládá z několika projektů:
* SSCIS – Hlavní projekt webové aplikace realizující návrhový vzor MVC. Obsahuje model, kontroléry i pohledy aplikace
* SSCISResources – Projekt se zdrojem statických textů, které jsou používány v pohledech aplikace
* MailService – Služba zajišťující odesílání emailových notifikací (v současnosti není funkční)
* SSCISTest – Projekt s jednotkovými testy aplikace
* DATABASE – Adresář s databázovými skripty pro vytvoření struktury datového modelu v databázovém systému Oracle a naplnění technických tabulek a číselníků
# 4. Datový model
V adresáři Model v projektu SSCIS jsou umístěny entitní třídy a jejich mapování na databázové objekty. V kořenu adresáře jsou umístěny třídy vygenerované Entity Frameworkem podle struktury databáze doplněné o notace jednotlivých atributů přesněji určujících jejich typ. Ve složce Meta jsou umístěny třídy modelu, které nejsou přímo mapovány na objekty databáze, ale jsou použity v některých usecasech a jejich obsah je dále do databáze uložen až pomocí metod kontrolérů.
# 5. Kontroléry
Kontroléry aplikace jsou umístěny v projektu SSCIS v adresáři Controllers. Jednotlivé kontroléry sdružují metody pro obsluhu webových požadavků, které spolu navzájem souvisí. Např. třída UsersControler obsahuje metody pro obsluhu webových požadavků usecasů souvisejících se správou uživatelů aplikace.
# 6. Pohledy
Pohledy se nachází ve složce Views, ve které jsou organizovány v podadresářích podle jednotlivých kontrolérů. Například pohledy kontroléru UsersController jsou umístěni v podadresáři Users.
# 7. Atributy
Třídy s atributy (konstrukce jazyka C#) jsou umístěny v projektu SSCIS v adresáři Attributes.
## 7.1 MultipleButton
Atribut MultipleButton slouží k obsluze jednoho formuláře jednoho pohledu dvěma různými tlačítky, přičemž každé zajistí zpracování odlišnou metodou kontroléru.
## 7.2 SSCISAuthorize
Atribut pro autorizaci metod kontrolérů v závislosti na roli uživatele. Ověří, zda má uživatel platnou Session a zda její role odpovídá požadované roli pro spuštění požadovaného usecasu.
# 8. Pomocné třídy
V adresáři Class v projektu SSCIS jsou umístěny pomocné třídy pro renderování speciálních komponent, parsování hodnot, generování CSV obsahu pro export, práci se session apod., které jsou využívány jednotlivými kontroléry.
# 9. Statický obsah a skripty
* SSCIS/Contents – Obrázky a soubory kaskádových stylů použité v aplikaci
* SSCIS/Scripts – JavaScript soubory, knihovna jQuery
# 10. Jednotkové testy
Jednotkové testy aplikace se nachází v projektu SSCISTest a kopírují strukturu adresáře projektu SSCIS. Pomocí jednotkových testů jsou testovány především pomocné třídy aplikace. Funkčnost samotných kontrolérů není pokryta jednotkovými testy, ale scénáři pro manuální testování.
Pro mockování objektů v rámci jednotkových testů je použita knihovna Moq.
# 11. Databázové skripty
Ve složce Database jsou umístěny SQL skripty pro vytvoření databáze aplikace. Skripty jsou očíslovány podle nutného pořadí jejich spuštění.
# 12. Statické texty
V projektu SSCISResources je umístěn soubor Resource.resx, který obsahuje statické texty pohledů ve struktuře slovník.
# 13. Služba pro odesílání emailů
( ... nedokončeno ... )