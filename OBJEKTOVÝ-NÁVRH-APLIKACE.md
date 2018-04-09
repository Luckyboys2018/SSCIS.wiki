# OBJEKTOVÝ NÁVRH APLIKACE pro Informační systém Student Support Centra 

## 1. Úvod 
### 1.1 Účel systému 
Cílem projektu je vytvořit funkční systém, který bude sloužit jako nástroj pro sestavování služeb SSC. Tento nástroj budou moci kromě správců používat i tutoři, kteří si v něm budou zapisovat služby v SSC, a studenti, kteří budou SSC navštěvovat a kteří v systému najdou aktuální rozpis služeb SSC.
V systému budou tedy vymezeny 3 role. Role správce, tutora a studenta. 
Systém bude umět automaticky vygenerovat rozpis služeb tutorů. Tento rozpis bude možné ručně upravit dle požadavků správce. Systém umožní registraci tutorů. V systému bude možné sledovat statistiky návštěvnosti SSC za určité období. Statistiky bude možné filtrovat podle fakult, podle předmětů a podle tutorů. Prostřednictvím systému také půjde rozesílat emailové notifikace uživatelům. Studenti, kteří budou chtít SSC navštěvovat si budou moci v systému zjistit rozpis služeb SSC, popř. se přihlásit na nějakou extra lekci. Studenti budou v systému vyplňovat dotazníky spokojenosti s výukou SSC. Tyto dotazníky bude následně možné vyexportovat do souboru.

## 1.2 Slovníček definic, pojmů a zkratek
* SSC – Student Support Centrum
* IIS – Internet Information Systém
* Web API – aplikační programové rozhraní aplikace
* WebAuth - autentizační systém pro webové stránky a webové aplikace
* MVC – Model-View-Controller – architektura systému
* Shibboleth – SSO služba
* SSO služba – single-sign-on – jedno přihlášení pro více aplikací

## 1.3 Odkazy na další dokumenty 
* [Dokument specifikace požadavků](https://github.com/Luckyboys2018/SSCIS/wiki/Dokument-specifikace-po%C5%BEadavk%C5%AF) 
* [Případy užití](https://github.com/Luckyboys2018/SSCIS/wiki/P%C5%99%C3%ADpady-u%C5%BEit%C3%AD-pro-Informa%C4%8Dn%C3%AD-syst%C3%A9m-Student-Support-Centra )
* [.NET Framework](https://docs.microsoft.com/cs-cz/dotnet/framework/ )
* [ASP.NET Framework](https://docs.microsoft.com/cs-cz/aspnet/overview )
* [Bootstrap Framework](https://getbootstrap.com/docs/4.0/getting-started/introduction/ )
* [Newtonsoft knihovna](https://www.newtonsoft.com/json/help/html/Introduction.htm )

## 2. Kontext a architektura systému
### 2.1 Kontext systému
 ![Kontextový diagram](http://www.home.zcu.cz/~hachaf/SSCIS/context_diagram_2.png)

### 2.2 Architektura systému

Architektura systému odpovídá návrhovému vzoru MVC (Model-View-Controller). Má 3 hlavní vrstvy Model, View, Controller. Mapování modelu na databázové objekty zajišťuje mezivrstva Databázový kontext. Dále aplikace využívá ke zprostředkování některých služeb (autorizace, emailové notifikace, …) příslušné submoduly.
![Architektura systému](http://www.home.zcu.cz/~hachaf/SSCIS/component_diagram.png)

### 2.3 Zvolená technologie, programovací jazyk ad., důvody
* **.NET Framework 4.5.2**– v současnosti spolu s Javou nejmodernější a nejpoužívanější programovací jazyk
* **ASP.NET MVC v6.1.3** – vhodné pro vytváření dynamických webových aplikací
* **Bootstrap (frond-end framework) v3.0.0** – snadná tvorba responzivního vzhledu aplikace
* **Knihovna jQuery v1.10.2** – obvyklý doplněk k Bootstrap Framework (vizuální změny aplikace)
* **Knihovna NewtonsoftJson v11.0.1** – populární JSON framework pro .NET aplikace 
(konverze mezi .NET objekty a JSON, tvorba JSON, jednoduché čtení JSON, ..)

## 3. Typy informací zpracovávané systémem
### 3.1 Vstupní a výstupní soubory
Aplikace nevyžaduje žádné vstupní soubory. 
Z aplikace bude možné exportovat do souboru vytvořené statistiky o docházce a spokojenosti s výukou SSC.  Půjde o soubory formátu .csv.
### 3.2 Struktura databáze
Strukturu databáze systému popisuje relační model databáze, který naleznete na Githubu – LuckyBoys2018/SSCIS/Wiki/Datový model.
[Model databáze](https://github.com/Luckyboys2018/SSCIS/wiki/Datov%C3%BD-model )  
 

## 4. Návrh systému
### 4.1 Diagramy 
#### 4.1.1 Diagram tříd modelu:
![Diagram tříd modelu](http://www.home.zcu.cz/~hachaf/SSCIS/model_class_diagram.png)

#### 4.1.2 Diagram tříd controlleru a služeb: 
![Diagram tříd controlleru](http://www.home.zcu.cz/~hachaf/SSCIS/controller_class_diagram.png)

#### 4.1.3 Diagram aktivit pro autorizaci:
Diagram popisuje průběh autorizace uživatele v rámci jednotlivých případů užití. 
![Diagram pro autorizaci](http://www.home.zcu.cz/~hachaf/SSCIS/authorization_activity_diagram.png)

#### 4.1.4 Deployment diagram: 
V rámci nasazení aplikace na produkční prostředí je nutné zajistit pouze nasazení aplikačního buildu a spuštění databázových SQL skriptů.
![Deployment diagram](http://www.home.zcu.cz/~hachaf/SSCIS/deployment_diagram.png)

### 4.2 Přehled tříd
1. SSCISSessionManager
2. HomeController
3. SSCISAuthorize
4. TutorApplicationsController

**4.2.2 Třída SSCISSessionManager**
Správa session uživatelů a ověřování platnosti. 

#### **4.2.2.1 Atributy**
* _private SSCISEntities db_ – kontext databáze
* _private SessionHashGenerator hashgenerator _– generátor hash pro ověřování

#### **4.2.2.2 Konstruktory**
Defaultní konstruktor

#### **4.2.2.3 Metody**
_public void SessionStart(string login, htttpSessionStateBase httpSession);_
* Ověří identitu uživatele podle zadaného loginu
* Nastartuje novou session
* Uloží do cookies ID a kontrolní hash session

_public void SessionDestroy(long sessionId, HttpSessionStateBase httpSession);_
* Zruší existující session

_public void CleanSession();_
* Odstraní sessions s vypršelou platností


#### **4.2.3 Třída HomeController**
Vrací pohledy jednotlivých případů užití

##### **4.2.3.1 Atributy**
private SSCISEntities db – kontext databáze

##### **4.2.3.2 Konstruktory**
Odděděný od třídy Controller

##### **4.2.3.3 Metody**
_public ActionResult Index();_
* Vrací View domovské stránky 

_public ActionResult Conact();_
* Vrací View stránky Kontakt

_public ActionResult HelpMe();_
* Vrací View stránky Potřebuji pomoct

_public ActionResult News();_
* Vrací View stránky Novinky

_[HttpGet]_
_public ActionResult Login(string validationMessage = 0);_
* Přesměruje uživatele na stránku s přihlašováním

_[HttpPost]_
_public ActionResult Login(MetaLogin model);_
* Zpracuje data pro přihlášení

#### **4.2.4 Třída TutorApplicationsController**
Vrací pohledy případů užití spojených s přihláškami tutorů.

##### **4.2.4.1 Atributy**
_private SSCISEntities db_ – kontext databáze

##### **4.2.4.2 Konstruktory**
Odděděný od třídy Controller

##### **4.2.4.3 Metody**
_public ActionResult Index();_
* Vrací pohled případu užití s formulářem žádosti tutora 

_[HttpGet]_
_public ActionResult Create(int count = 1);_
* Vrací pohled případu užití vytvoření nové žádosti

_[HttpPost]_
_public ActionResult Create(MetatTutorApplication model);_
* Zpracuje požadavek na vytvoření nové žádosti

_public ActionResult Accept(int id);_
* Schválí žádost tutora

_public ActionResult Decline(int? id);_
* zamítne žádost tutora

_public ActionResult Delete(int? id);_
* Vrací pohled případu užití pro smazání žádosti

_[HttpPost]_
_public ActionResult DeleteConfirmed(int? id);_
* Smaže žádost tutora

#### **4.2.5 Třída SSCISAuthorize**
Dědí od třídy ActionFilterAttribute.
Autorizuje metody kontroleru.

##### **4.2.5.1 Atributy**
* public string AccessLevel – definuje příznak role, která má práva na autorizovanou metodu
* private SSCISSessionManager sessionManager – session manager

##### **4.2.5.2 Konstruktory**
Odděděný od třídy ActionFilterAttribute

##### **4.2.5.3 Metody**
public override void OnActionExecuting(ActionExecutingContext filterContext);
* autorizuje metody kontroleru


