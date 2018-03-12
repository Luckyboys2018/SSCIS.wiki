# Případy užití pro Informační systém Student Support Centra

## Tabulka případů užití:

Uživatel má přístupová práva nejen k případům užití přiřazeným k jeho roli, ale automaticky i k těm, které jsou přiřazeny podřízeným rolím, tj. tutor má přístup k případům užití přiřazeným přihlášenému i nepřihlášenému uživateli. 



<table>
<tr><th>Role</th><th>Případ užití</th></tr>
<tr><td>Správce</td><td>Správa tutorů</td></tr>
<tr><td>Správce</td><td>Správa rozvrhových akcí</td></tr>
<tr><td>Správce</td><td>Úprava statického obsahu webu</td></tr>
<tr><td>Správce</td><td>Prohlížení statistik</td></tr>
<tr><td>Tutor</td><td>Vytváření svých rozvrhových akcí</td></tr>
<tr><td>Přihlášený uživatel</td><td>Zápis na nepotvrzenou rozvrhovou akci</td></tr>
<tr><td>Přihlášený uživatel</td><td>Podání přihlášky na roli tutora</td></tr>
<tr><td>Přihlášený uživatel</td><td>Vyplnění dotazníku</td></tr>
<tr><td>Nepřihlášený uživatel</td><td>Prohlížení schválených rozvrhových akcí</td></tr>
</table>
	
 
## Případy užití: 


<table>
<tr><td>Případ užití č.:</td><td>1</td></tr>
<tr><td>Název případu užití:</td><td>Správa tutorů</td></tr>
<tr><td>Role:</td><td>Správce</td></tr>
<tr><td>Popis:</td><td>Správce má možnost potvrdit žádosti uživatelů, kteří se chtějí stát tutory, nebo může právo tutora odebrat.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému jako správce</td></tr>
<tr><td>Přidělení role tutora:</td><td>1. Správce si zobrazí aktuálně podané přihlášky.</td></tr>
<tr><td></td><td>2. Vybere si konkrétní přihlášku a zobrazí se mu detail.</td></tr>
<tr><td></td><td>3. Uvidí předměty a známky uvedené tutorem.</td></tr>
<tr><td></td><td>4. Má možnost filtrovat předměty tutora.</td></tr>
<tr><td></td><td>5. Potvrdí, nebo odmítne přihlášku tutora.</td></tr>
<tr><td>Odebrání role tutora:</td><td>1. Správce si zobrazí seznam tutorů.</td></tr>
<tr><td></td><td>2. Vybere konkrétního tutora, kterému chce odebrat roli.</td></tr>
<tr><td></td><td>3. Odebere mu roli tutora.</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>


***

<table>
<tr><td>Případ užití č.:</td><td>2</td></tr>
<tr><td>Název případu užití:</td><td>Správa rozvrhových akcí</td></tr>
<tr><td>Role:</td><td>Správce</td></tr>
<tr><td>Popis:</td><td>Správce má možnost potvrdit navržené rozvrhové akce a přiřadit jim tutora.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému jako správce</td></tr>
<tr><td>Schválení rozvrhové akce:</td><td>1. Správce si zobrazí navržené rozvrhové akce.</td></tr>
<tr><td></td><td>2. Stanoví přesný čas rozvrhových akce.</td></tr>
<tr><td></td><td>3. Vybere si tutory, kteří se na ně přihlásili.</td></tr>
<tr><td></td><td>4. Schválí akce a přiřadí jim tutory.</td></tr>
<tr><tdZrušení rozvrhové akce:</td><td>1. Správce si schválené rozvrhové akce.</td></tr>
<tr><td></td><td>2. Vyplní poznámku ke zrušení konkrétní akce. </td></tr>
<tr><td></td><td>3. Zruší ji.</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>

	

***


<table>
<tr><td>Případ užití č.:</td><td>3</td></tr>
<tr><td>Název případu užití:</td><td>Úprava statického obsahu webu</td></tr>
<tr><td>Role:</td><td>Správce</td></tr>
<tr><td>Popis:</td><td>Správce má možnost upravit statický obsah webu.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému jako správce</td></tr>
<tr><td>Činnost:</td><td>1. Správce vybere jednu z předdefinovaných oblastí</td></tr>
<tr><td></td><td>2. Přejde do editačního módu</td></tr>
<tr><td></td><td>3. Upraví obsah</td></tr>
<tr><td></td><td>4. Uloží změny.</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table> 


***


<table>
<tr><td>Případ užití č.:</td><td>4</td></tr>
<tr><td>Název případu užití:</td><td>Prohlížení statistik</td></tr>
<tr><td>Role:</td><td>Správce</td></tr>
<tr><td>Popis:</td><td>Správce má možnost prohlédnout statistiky.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému jako správce</td></tr>
<tr><td>Činnost:</td><td>1. Správce si vybere oblast statistik.</td></tr>
<tr><td></td><td>2. Prohlédne si je</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>


***

<table>
<tr><td>Případ užití č.:</td><td>5</td></tr>
<tr><td>Název případu užití:</td><td>Vytváření svých rozvrhových akcí</td></tr>
<tr><td>Role:</td><td>Tutor</td></tr>
<tr><td>Popis:</td><td>Tutor má možnost vytvořit si vlastní rozvrhové akce.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému jako tutor</td></tr>
<tr><td>Činnost:</td><td>1. Tutor si vybere den a čas rozvrhové akce.</td></tr>
<tr><td></td><td>2. Uloží výběr.</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>


***


<table>
<tr><td>Případ užití č.:</td><td>6</td></tr>
<tr><td>Název případu užití:</td><td>Zápis na nepotvrzenou rozvrhovou akci</td></tr>
<tr><td>Role:</td><td>Přihlášený uživatel</td></tr>
<tr><td>Popis:</td><td>Uživatel má možnost se individuálně přihlásit na nepotvrzenou rozvrhovou akci.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému.</td></tr>
<tr><td>Činnost</td><td>1. Přihlášený uživatel uvidí kromě potvrzených akcí i ty nepotvrzené.</td></tr>
<tr><td></td><td>2. Vybere si akci, o kterou má zájem.</td></tr>
<tr><td></td><td>3. Vyplní detailní informace, o kterou látku by měl zájem.</td></tr>
<tr><td></td><td>4. Odešle formulář s poptávkou, notifikuje tutora.</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>


***


<table>
<tr><td>Případ užití č.:</td><td>7</td></tr>
<tr><td>Název případu užití:</td><td>Podání přihlášky na roli tutora</td></tr>
<tr><td>Role:</td><td>Přihlášený uživatel</td></tr>
<tr><td>Popis:</td><td>Uživatel má možnost podat přihlášku na roli tutora.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému.</td></tr>
<tr><td>Činnost:</td><td>1.Uživatel vyplní předměty, které chce doučovat.</td></tr>
<tr><td></td><td>2. Vyplní hodnocení z těchto předmětů.</td></tr>
<tr><td></td><td>3. Odešle přihlášku</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>
	

***


<table>
<tr><td>Případ užití č.:</td><td>8</td></tr>
<tr><td>Název případu užití:</td><td>Vyplnění dotazníku</td></tr>
<tr><td>Role:</td><td>Přihlášený uživatel</td></tr>
<tr><td>Popis:</td><td>Přihlášený uživatel má možnost vyplnit dotazník týkající se proběhnuté akce.</td></tr>
<tr><td>Předpoklady:</td><td>Uživatel je přihlášený do systému</td></tr>
<tr><td>Činnost:</td><td>1. Uživatel vybere rozvrhovou akci, které se zúčastnil.</td></tr>
<tr><td></td><td>2. Vyplnění hodnocení akce a tutora.</td></tr>
<tr><td></td><td>3. Odešle dotazník.</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>


***


<table>
<tr><td>Případ užití č.:</td><td>9</td></tr>
<tr><td>Název případu užití:</td><td>Prohlížení schválených rozvrhových akcí</td></tr>
<tr><td>Role:</td><td>Nepřihlášený uživatel</td></tr>
<tr><td>Popis:</td><td>Nepřihlášený uživatel má možnost prohlížení schválených rozvrhových akcí.</td></tr>
<tr><td>Předpoklady:</td><td>Žádné</td></tr>
<tr><td>Činnost:</td><td>1. Uživatel bez přihlášení vidí v seznamu rozvrhových akcí pouze akce schválené správcem.</td></tr>
<tr><td>Priorita:</td><td>Nutné</td></tr>
<tr><td>Speciální požadavky:</td><td>Žádné</td></tr>
</table>



























