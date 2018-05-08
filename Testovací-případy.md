<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
</head>
<body>
<p style="text-align: center;"><img alt="TestLink logo" title="configure using $tlCfg-&gt;document_generator-&gt;company_logo" height="53" src="http://home.zcu.cz/~hachaf/SSCIS/testlink.png"></p></div>
<h2 class="general" style="page-break-before: always">Pozn: Testovat dle čísel testů, ne podle vygenerovaného pořadí!</h2>
<p class="general" style="page-break-before: always">tj. TC.01.00, TC.01.01, TC.01.02, ...</p>
<h1 class="general" style="page-break-before: always">Obsah</h1><div class="toc"><b><p style="padding-left: 20px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_1">1.TS.01.Hlavní tok - Happy day scenario</a></p></b>
<p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1038">1-1: TC.01.05.Schvalování tutorů</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1041">1-2: TC.01.07.Schválení rozvrhových akcí</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1043">1-3: TC.01.13.Přidání novinky</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1045">1-4: TC.01.12.Exportování zpětných vazeb</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1049">1-6: TC.01.06.Vytváření rozvrhových akcí</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1051">1-7: TC.01.04.Podání přihlášky na roli tutora - ke schválení</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1053">1-8: TC.01.10.Vyplnění dotazníku zpětné vazby</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1055">1-9: TC.01.01.Prohlížení schválených rozvrhových akcí</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1071">1-10: TC.01.02.Podání přihlášky na roli tutora - k zamítnutí</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1089">1-12: TC.01.03.Zamítnutí tutorů</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1107">1-14: TC.01.08.Zrušení rozvrhových akcí</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1114">1-15: TC.01.09.Vygenerování QR kódu pro feedback</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1129">1-16: TC.01.11.Zobrazení zpětných vazeb</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1142">1-17: TC.01.14.Úprava novinky</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1149">1-18: TC.01.15.Vymazání novinky</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1154">1-19: TC.01.00.Uživatelský profil</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1158">1-20: TC.01.18.Úprava uživatele</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1165">1-21: TC.01.17.Vymazání předmětů</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1178">1-23: TC.01.16.Úprava předmětu</a></p><p style="padding-left: 45px;"><a href="http://localhost:81/testlink/lib/results/printDocument.php?type=testspec&amp;level=testproject&amp;allOptionsOn=1&amp;format=0&amp;id=1018&amp;form_token=1696955640#toc_tc1184">1-24: TC.01.19.Vymazání uživatele</a></p></div><a name="toc_"></a>
<h1 class="doclevel">1.Test Suite : TS.01.Hlavní tok - Happy day scenario</h1>
<div><p>
	Otestování hlavního toku aplikace (tj. chování aplikace při správném používání).</p>
</div><a name="toc_tc1038"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-1: TC.01.05.Schvalování tutorů&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce schvalovat nové tutory.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Žádosti tutorů.</strong></p>
</td><td><p>
	Zobrazí se vám stránka<strong> Žádosti tutorů&nbsp;</strong>s tabulkou všech žádostí o tutorství.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V tabulce najděte žádost, kterou jste odeslal/a v rámci testu&nbsp;<strong>TC.01.04.Podání přihlášky na roli tutora - ke schválení.</strong></p>
</td><td></td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	V posledním sloupci tabulky klikněte u dané žádosti na tlačítko&nbsp;<strong>Detail.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám detail žádosti.</p>
</td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	V dolní části detailu žádosti klikněte na tlačítko&nbsp;<strong>Schválit.</strong></p>
</td><td><p>
	Zobrazí se vám zpátky stránka&nbsp;<strong>Žádosti tutorů</strong>, ve kterém se již nebude nacházet vámi schválená žádost tutora.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">5.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.01:  Správa tutorů<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1041"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-2: TC.01.07.Schválení rozvrhových akcí&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce schválit nové rozvrhové akce.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku <strong>Seznam lekcí</strong>.&nbsp;</p>
</td><td><p>
	Zobrazí se vám stránka <b>Seznam lekcí</b> s tabulkou navrhovaných lekcí.</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V tabulce navrhovaných lekcí najděte jednu z vytvořených lekcí, které jste vytvořili v rámci testu <strong>TC.01.06</strong>.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	V posledním sloupci tabulky klikněte u dané události na tlačítko&nbsp;<strong>Schválit.</strong></p>
</td><td><p>
	Ve sloupci&nbsp;<strong>Schváleno&nbsp;</strong>se změní hodnota u dané události z&nbsp;<strong>Ne&nbsp;</strong>na&nbsp;<strong>Ano</strong>.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.02:  Správa rozvrhových akcí<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1043"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-3: TC.01.13.Přidání novinky&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce přidat novinku do sekce Novinky.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Novinky.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Novinky.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Klikněte na tlačítko&nbsp;<strong>Vytvořit novinku.</strong></p>
</td><td><p>
	Zobrazí se vám stránka <strong>Vytvořit novinku&nbsp;</strong>s formulářem pro vytvoření novinky.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Do textové pole s popisem&nbsp;<strong>Nadpis&nbsp;</strong>zadejte název novinky (libovolný text).</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Do textového pole s popisem <strong>Obsah</strong><strong>&nbsp;</strong>zadejte obsah novinky (libovolný text).</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Vytvořit.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Novinky</strong>, kde se na prvním místě objeví vámi vytvořená novinka.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.03:  Úprava statického obsahu webu<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1045"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-4: TC.01.12.Exportování zpětných vazeb&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce exportovat zpětné vazby uživatelů do souboru formátu .csv.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Statistiky.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Statistiky.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Feedback.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Generování souboru s feedbacky.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Zadejte, za jaké časové období chcete statistiky zobrazit<br>
	(např. od 1. února 2018 do 1. června 2018).</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Generuj</strong><strong>.&nbsp;</strong></p>
</td><td><p>
	Automaticky se vám stáhne soubor&nbsp;<strong>feedback.csv&nbsp;</strong>se všemi zpětnými vazbami za vámi vybrané období.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.04:  Prohlížení zpětných vazeb<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1049"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-6: TC.01.06.Vytváření rozvrhových akcí&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva tutora vytvořit si vlastní rozvrhové akce.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako tutor.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Vypsat lekci.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Vypsat lekci&nbsp;</strong>s formulářem pro vypsání nové lekce.</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Ve formuláři vyplňte libovolné datum i libovolný čas začátku a čas konce vaší lekce.&nbsp;</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Hodnoty polí P<strong>ředmět </strong>a <strong>T</strong><strong>utor </strong>jsou předvybrané za vás (předmět vám přidělený je <strong>MAT</strong> a jako tutor jste vybraní samozřejmě vy).&nbsp;</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Na závěr stiskněte tlačítko&nbsp;<strong>Vytvořit událost</strong>.&nbsp;</p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Moje lekce</strong>, kde uvidíte vámi právě vytvořenou událost.&nbsp;<br>
	Tato událost má zatím ve sloupečku&nbsp;<strong>Schváleno&nbsp;</strong>hodnotu&nbsp;<strong>Ne.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	Celý test opakujte znovu a vytvořte tak ještě jednu novou událost (jiné datum, jiný čas).&nbsp;</p>
</td><td></td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5"></td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.05:  Vytváření rozvrhových akcí<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1051"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-7: TC.01.04.Podání přihlášky na roli tutora - ke schválení&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva přihlášeného uživatele podat si přihlášku na roli tutora.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Chci pomáhat.</strong></p>
</td><td><p>
	Zobrazí se vám stránka <strong>Chci pomáhat </strong>se žádostí o tutorství.</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Ve formuláři&nbsp;<strong>Žádost o tutorství&nbsp;</strong>klikněte na tlačítko&nbsp;<strong>Přidat předmět.</strong></p>
</td><td><p>
	Ve formuláři se vám zobrazí dvě nová pole (výběrové seznamy).&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	V poli s popisem <strong>Předmět&nbsp;</strong>vyberte předmět <strong>KMA/MA1</strong> .</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	V poli s popisem <strong>Známka&nbsp;</strong>vyberte známku 3.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	V poli s popisem&nbsp;<strong>Předmět&nbsp;</strong>vyberte předmět&nbsp;<strong>KMA/MA2</strong>&nbsp;.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">6</td><td><p>
	V poli s popisem&nbsp;<strong>Známka&nbsp;</strong>vyberte známku 3.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">7</td><td><p>
	Klikněte na tlačítko <strong>Odeslat</strong>.</p>
</td><td><p>
	Zobrazí se vám stránka s hlášením o tom, že vaše přihláška byla odeslána.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">2.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.06:  Podání přihlášky na roli tutora<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1053"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-8: TC.01.10.Vyplnění dotazníku zpětné vazby&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva přihlášeného uživatele vyplnit dotazník zpětné vazby k navštívené lekci.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému.</li>
	<li>
		Má k dispozici unikátní QR kód lekce či přímý odkaz na formulář zpětné vazby.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	Pomocí QR kódu či odkazu přejděte na formulář zpětné vazby.</p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Feedback.</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Do textového pole s popisem <strong>Text&nbsp;</strong>napište zpětnou vazbu k lekci (libovolný text).</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Odeslat.</strong></p>
</td><td><p>
	Zobrazí se vám stránka s hlášením o tom, že vaše zpráva byla odeslána.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">2.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.07:  Vyplnění dotazníku<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1055"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-9: TC.01.01.Prohlížení schválených rozvrhových akcí&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování prohlížení schválených rozvrhových akcí.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><p>
	Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</p>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	Zkontrolujte, že se nacházíte na domovské stránce aplikace.</p>
</td><td><p>
	V hlavním menu je zvýrazněna záložka&nbsp;<strong>Domů.</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Na stránce se nachází tabulka s názvem&nbsp;<strong>Rozvrh pravidelných hodin.&nbsp;</strong></p>
<p>
	Rozvrh se nachází v horní části okna pod částí nazvanou Aktualita.&nbsp;<br>
	&nbsp;</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Potřebuji pomoct.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Potřebuji pomoct.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	V horní části této stránky se opět nachází tabulka s názvem&nbsp;<strong>Rozvrh pravidelných hodin.&nbsp;</strong></p>
</td><td></td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.08:  Prohlížení schválených rozvrhových akcí<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1071"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-10: TC.01.02.Podání přihlášky na roli tutora - k zamítnutí&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva přihlášeného uživatele podat si přihlášku na roli tutora.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Chci pomáhat.</strong></p>
</td><td><p>
	Zobrazí se vám stránka <strong>Chci pomáhat </strong>se žádostí o tutorství.</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Ve formuláři&nbsp;<strong>Žádost o tutorství&nbsp;</strong>klikněte na tlačítko&nbsp;<strong>Přidat předmět.</strong></p>
</td><td><p>
	Ve formuláři se vám zobrazí dvě nová pole (výběrové seznamy).&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	V poli s popisem <strong>Předmět&nbsp;</strong>vyberte předmět <strong>KMA/MA1</strong> .</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	V poli s popisem <strong>Známka&nbsp;</strong>vyberte známku 1.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	V poli s popisem&nbsp;<strong>Předmět&nbsp;</strong>vyberte předmět&nbsp;<strong>KMA/MA2</strong>&nbsp;.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">6</td><td><p>
	V poli s popisem&nbsp;<strong>Známka&nbsp;</strong>vyberte známku 1.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">7</td><td><p>
	Klikněte na tlačítko <strong>Odeslat</strong>.</p>
</td><td><p>
	Zobrazí se vám stránka s hlášením o tom, že vaše přihláška byla odeslána.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">2.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.06:  Podání přihlášky na roli tutora<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1089"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-12: TC.01.03.Zamítnutí tutorů&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce zamítat nové tutory.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Žádosti tutorů.</strong></p>
</td><td><p>
	Zobrazí se vám stránka<strong> Žádosti tutorů&nbsp;</strong>s tabulkou všech žádostí o tutorství.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V tabulce najděte žádost, kterou jste odeslal/a v rámci testu&nbsp;<strong>TC.01.02.Podání přihlášky na roli tutora - k zamítnutí.</strong></p>
</td><td></td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	V posledním sloupci tabulky klikněte u dané žádosti na tlačítko&nbsp;<strong>Detail.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám detail žádosti.</p>
</td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	V dolní části detailu žádosti klikněte na tlačítko <strong>Zamítnout.</strong></p>
</td><td><p>
	Zobrazí se vám zpátky stránka&nbsp;<strong>Žádosti tutorů</strong>, ve kterém se již nebude nacházet vámi zamítnutá žádost tutora.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">2.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.01:  Správa tutorů<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1107"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-14: TC.01.08.Zrušení rozvrhových akcí&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce zrušit rozvrhové akce.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku <strong>Seznam lekcí</strong>.&nbsp;</p>
</td><td><p>
	Zobrazí se vám stránka <b>Seznam lekcí</b> s tabulkou navrhovaných lekcí.</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V tabulce navrhovaných lekcí najděte druhou z vytvořených lekcí, které jste vytvořili v rámci testu <strong>TC.01.06</strong>.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	V posledním sloupci tabulky klikněte u dané události na tlačítko <strong>Zrušit.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Zrušení události</strong>.</p>
</td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Do formuláře uveďte důvod zrušení události (lekce).</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Zrušit.</strong></p>
</td><td><p>
	Zobrazí se vám opět stránka <b>Seznam lekcí&nbsp;</b>s tabulkou navrhovaných lekcí.<br>
	Ve sloupci&nbsp;<strong>Zrušeno</strong><strong>&nbsp;</strong>se změní hodnota u dané události z&nbsp;<strong>Ne&nbsp;</strong>na&nbsp;<strong>Ano,&nbsp;</strong>ve sloupci&nbsp;<strong>Poznámka ke zrušení&nbsp;</strong>se objeví vámi uvedený důvod zrušení události.&nbsp;&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.02:  Správa rozvrhových akcí<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1114"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-15: TC.01.09.Vygenerování QR kódu pro feedback&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování generování QR kódu/odkazu potřebného pro vyplnění feedbacku na lekci.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a></li>
	<li>
		Uživatel je přihlášen do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Seznam lekcí.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Seznam lekcí&nbsp;</strong> s tabulkou navrhovaných lekcí.</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V tabulce najděte vaši schválenou lekci a v posledním sloupci tabulky klikněte na tlačítko&nbsp;<strong>Detail.</strong></p>
</td><td><p>
	Zobrazí se vám stránka <strong>Detaily</strong> s detailem události.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Pod detailem události klikněte na tlačítko&nbsp;<strong>Generuj odkaz pro feedback</strong>.</p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Generování QR kódu</strong>.</p>
</td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Na stránce se nachází unikátní QR kód a pod ním také přímý odkaz na formulář zpětné vazby.&nbsp;</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	Tento odkaz si uložte. Budete ho potřebovat v dalším testu.&nbsp;</p>
</td><td></td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1129"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-16: TC.01.11.Zobrazení zpětných vazeb&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce prohlédnout si zpětné vazby uživatelů.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V menu klikněte na záložku&nbsp;<strong>Statistiky.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Statistiky.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Feedback.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Generování souboru s feedbacky.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Zadejte, za jaké časové období chcete statistiky zobrazit<br>
	(např. od 1. února 2018 do 1. června 2018).</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Zobrazit.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám zpětné vazby za vámi vybrané období.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.04:  Prohlížení zpětných vazeb<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1142"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-17: TC.01.14.Úprava novinky&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce upravit novinku v sekci Novinky.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Novinky.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Novinky.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Vyberte libovolnou novinku a klikněte na tlačítko&nbsp;<strong>Upravit.</strong></p>
</td><td><p>
	Zobrazí se vám stránka <strong>Upravit&nbsp;</strong>s formulářem pro úpravu novinky.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Upravte nadpis či obsah novinky.</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Stiskněte tlačítko <strong>Uložit.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Novinky</strong> s vámi upravenou novinkou.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.03:  Úprava statického obsahu webu<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1149"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-18: TC.01.15.Vymazání novinky&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce vymazat novinku v sekci Novinky.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Novinky.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Novinky.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	Vyberte libovolnou novinku a klikněte na tlačítko <strong>Smazat.</strong></p>
</td><td><p>
	Zobrazí se vám stránka <strong>Vymazat&nbsp;</strong>s detailem novinky a dotazem, zda tuto novinky chcete opravdu smazat.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Stiskněte tlačítko <strong>Smazat</strong><strong>.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Novinky&nbsp;</strong>již bez smazané novinky.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.03:  Úprava statického obsahu webu<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1154"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-19: TC.01.00.Uživatelský profil&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování viditelnosti uživatelského profilu.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz</a>.</li>
	<li>
		Uživatel je přihlášený do systému.</li>
</ol>
<p>
	&nbsp;</p>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na svůj login.</p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Detaily </strong> s vaším uživatelským profilem.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V detailech vidíte své jméno, příjmení, login, datum a čas vytvoření vašeho profilu, studentské číslo (nepovinné) a vaši roli.&nbsp;</p>
</td><td></td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.08:  Prohlížení schválených rozvrhových akcí<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1158"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-20: TC.01.18.Úprava uživatele&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce upravit detail uživatele.</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Uživatelé</strong><strong>.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Uživatelé.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V seznamu uživatelů vyberte uživatele, kterého chcete upravit (např. sebe). Stiskněte tlačítko&nbsp;<strong>Upravit</strong><strong>.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka <strong>Upravit&nbsp;</strong>s formulářem pro úpravu uživatele.</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Upravte dle libosti detail uživatele (např. změňte mu jméno či příjmení).</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Uložit</strong><strong>.</strong></p>
</td><td><p>
	Zobrazí se vám opět stránka&nbsp;<strong>Uživatelé, </strong>kde již uvidíte vaši&nbsp;provedenou změnu uživatele.&nbsp;</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.09:  Manipulace s daty<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1165"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-21: TC.01.17.Vymazání předmětů&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce vymazat vyučovaný/reálný předmět.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Správa předmětů.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Správa předmětů.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V seznamu předmětů vyberte předmět, který chcete smazat (např. KMA/ZM2). Stiskněte tlačítko&nbsp;<strong>Smazat.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Smazat&nbsp;</strong>s detailem předmětu a dotazem, zda si opravdu přejete smazat vybraný předmět.</p>
</td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Smazat.</strong></p>
</td><td><p>
	Zobrazí se vám opět stránka&nbsp;<strong>Správa předmětů</strong>, již bez vámi smazaného předmětu.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.09:  Manipulace s daty<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1178"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-23: TC.01.16.Úprava předmětu&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce upravit detail vyučovaného/reálného předmětu.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Správa předmětů.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Správa předmětů.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V seznamu předmětů vyberte předmět, který chcete upravit (např. KMA/ZM2). Stiskněte tlačítko&nbsp;<strong>Upravit.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Upravit&nbsp;</strong>s formulářem pro úpravu předmětu.</p>
</td><td></td><td></td></tr><tr><td width="5">3</td><td><p>
	Upravte detail předmětu (např. v poli s popisem&nbsp;<strong>Nadřazený předmět&nbsp;</strong>vyberte hodnotu MAT)</p>
</td><td></td><td></td><td></td></tr><tr><td width="5">4</td><td><p>
	Stiskněte tlačítko <strong>Vytvořit</strong><strong>.</strong></p>
</td><td><p>
	Zobrazí se vám opět stránka&nbsp;<strong>Správa předmětů&nbsp;</strong>s uloženými změnami předmětu.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.09:  Manipulace s daty<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<a name="toc_tc1184"></a><p>&nbsp;</p><div> <table class="tc" width="90%"><tbody><tr><th colspan="6">Test Case 1-24: TC.01.19.Vymazání uživatele&nbsp;<span style="font-size: 80%;">[Version  : 1]</span></th></tr>
<tr><td width="20%" valign="top"><span class="label">Author:</span></td><td colspan="5">tauchenl</td></tr>
<tr><td colspan="6"><span class="label">Summary:</span><br><p>
	Testování práva správce vymazat uživatele.&nbsp;</p>
</td></tr><tr><td colspan="6"><span class="label">Preconditions:</span><br><ol>
	<li>
		Je zobrazena stránka&nbsp;<a href="http://ourea98.zcu.cz/">http://ourea98.zcu.cz/</a>.</li>
	<li>
		Uživatel je přihlášený do systému jako správce.</li>
</ol>
</td></tr><tr><td><span class="label">#:</span></td><td><span class="label">Step actions:</span></td><td><span class="label">Expected Results:</span></td><td><span class="label">Execution notes:</span></td><td><span class="label">Execution Status:</span></td></tr><tr><td width="5">1</td><td><p>
	V hlavním menu klikněte na záložku&nbsp;<strong>Uživatelé.&nbsp;</strong></p>
</td><td><p>
	Zobrazí se vám stránka U<strong>živatelé.&nbsp;</strong></p>
</td><td></td><td></td></tr><tr><td width="5">2</td><td><p>
	V seznamu uživatelů vyberte uživatele, kterého chcete smazat (např. sebe, toto je poslední test :-)). Stiskněte tlačítko&nbsp;<strong>Smazat.</strong></p>
</td><td><p>
	Zobrazí se vám stránka&nbsp;<strong>Smazat&nbsp;</strong>s detailem předmětu a dotazem, zda si opravdu přejete smazat vybraného uživatele.</p>
</td><td></td><td></td></tr><tr><td width="5">5</td><td><p>
	Stiskněte tlačítko&nbsp;<strong>Smazat.</strong></p>
</td><td><p>
	Zobrazí se vám opět stránka&nbsp;<strong>Uživatelé</strong>, již bez vámi smazaného uživatele.</p>
</td><td></td><td></td></tr><tr><td width="20%" valign="top"><span class="label">Execution type:</span></td><td colspan="5">Manual</td></tr>
<tr><td width="20%" valign="top"><span class="label">Estimated exec. duration (min):</span></td><td colspan="5">1.00</td></tr>
<tr><td width="20%" valign="top"><span class="label">Importance:</span></td><td colspan="5">Medium</td></tr>
<tr><td colspan="6"></td></tr><tr><td width="20%" valign="top"><span class="label">Requirements</span></td><td colspan="5">RQM.01.09:  Manipulace s daty<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Keywords:</span></td><td colspan="5">&nbsp;None<br></td></tr>
<tr><td width="20%" valign="top"><span class="label">Last Result</span></td><td colspan="5"><b>Not Run</b></td></tr>
</tbody></table>
</div>
<div class="doc_title"><p>Test Specification</p></div>
<div class="doc_title" style="text-align:left;margin: auto;"><p>Test Project: ZSWI</p></div>
<div class="summary"><p id="printedby">Printed by TestLink on 05/08/2018</p></div>
<div class="pagefooter" id="copyright">2012 © TestLink Community</div>
</body></html>