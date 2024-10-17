## Paveikslėlių kokybės išlaikymas arba vektoriniai paveikslėliai

<a href="https://en.wikipedia.org/wiki/Vector_graphics"><img align="right" title="Example showing comparison of vector graphics and raster graphics upon magnification, Wikipedia" src="https://github.com/radiskis/ftmc-info/assets/2863891/e91d2322-dc23-4a5d-8a78-9b22a18538fb" width=20% height=20%></a>

Siekiant išsaugoti paveikslėlių kokybę publikacijose yra būtina į tai atkreipti dėmesį, kitu atveju vienu netinkamu žingsniu galima ženkliai suprastinti kokybę paveikslėlių, su kurių turiniu buvo dirbama savaites. Be to, kokybiški paveikslėliai esant reikalui gali būti pritaikyti ir kokybiškų knygų, ataskaitų ar kitų profesionalių publikacijų leidimui.

**Vektorine grafika (formatai: SVG, EMF, EPS, PDF ir pan.) turėtų pateikiama daugelis grafinės informacijos** (grafikai, lentelės, tekstas, schemos, formulės ir t.t.), galima didinti, mažinti, redaguoti neprarandant kokybės. Vektorinių paveikslėlių raiška yra begalinė.

**Rastrinė grafika (PNG, WEBP, JPEG, TIFF, BMP ir pan.) yra skirta nuotraukoms ir kitokiems specifiniams vaizdams** (pvz., 3D 
modeliavimo programų), kurie negali būti pateikiami vektorine grafika.

Labai svarbus rastrinių paveikslėlių parametras yra raiška (angl., resolution), išreiškiama taškų skaičiumi, pvz., 1920x1080 px. Nuo raiškos ir galutinės medijos (ekranas, atspausdinta nuotrauka, žurnalas ir pan.) priklauso galimi didžiausi fiziniai vaizdo matmenys, kada nebus matomo kokybės praradimo. Skirtingoms medijoms susieti vaizdų raišką su fiziškai atvaizduojamais matmenimis įvedamas [DPI (angl., dots per inch)](https://en.wikipedia.org/wiki/Dots_per_inch) parametras, pvz., kokybiško ekrano DPI = 200 dots/in, spaudinių DPI bent 600 dots/in. Galime įvertinti, kad norint atspausdint kokybišką fizinio A4 dydžio rastrinį paveikslėlį yra reikalinga bent 4962 x 7020 px raiška.

Rastrinės grafikos formatai skirstomi į:
<a href="https://en.wikipedia.org/wiki/Compression_artifact"><img align="right" title="The example of compression artifacts used in the JPEG algorithm contributed by User:Jclin, Wikipedia" src="https://github.com/radiskis/ftmc-info/assets/2863891/87a0191d-f8c7-4627-ae53-a28fd933f777" width=10% height=10%></a>
* nuostolingai suglaudintus (JPEG ir pan.) - **paveikslėlio kokybė prastėja** neatstatomai su kiekvienu atidarymo-redagavimo-saugojimo ciklu; suglaudinimo artefaktų (triukšmų) išvengimui reikia naudoti kuo geresnę glaudinimo kokybę (angl., quality);
* be nuostolių suglaudintus (PNG, BMP, ir pan.) - **paveikslėlio kokybė nesikeičia** nepriklausomai nuo atidarymo-redagavimo-saugojimo ciklų.

Kai kurie formatai (WEBP, TIFF ir pan.) gali saugoti tiek nuostolingai suglaudintus, tiek be nuostolių suglaudintus vaizdus, tad reikia būti atidiems!

Pakalbėkim, kaip išlaikyti kokybę skirtingose programose. **‼️Visada pasilikite pradinius paveikslėlių šaltinius, kad esant reikalui galėtumėte atlikti reikiamus pakeitimus.**



### Microsoft Office (Word, PowerPoint, Excel)
Microsoft produktai leidžia paprastai ir greitai paruošti paveikslėlius, bet naudojant Microsoft įrankius yra būtina stebėti, kaip paveikslėliai keičiami, kad būtų išvengta kokybės praradimo. Taip pat reikia žinoti, kad **Microsoft produktai ženkliai pablogina rastrinių paveikslėlių kokybę eksportuojant PDF ar spausdinant**, tad tai dar viena paskata visada naudoti vektorinius paveikslėlius.

**EMF - 👍 geriausias paveikslėlių formatas Microsoft produktuose**. EMF paveikslėlius galima eksportuoti ir importuoti į Microsoft produktus neprarandant kokybės.
> Norint panaudoti Excel diagramą, ar kitą grafiką jį galima nukopijuoti ir įdėti Word dokumente, bet yra būtina naudoti `Įklijuoti > Specialusis įklijavimas... > Paveikslėlis (išplėstinis metafailas)` arba anglų k. `Paste > Paste Special... > Picture (Enhanced Metafile)`.
> **Jokiu būdu nenaudoti funkcijos "Įklijuoti kaip paveikslėlį" arba "Paste as a Picture"**, nes bus pagadinama kokybė.

**SVG 🤔 failus Microsoft produktuose galima tik paveikslėlių perkėlimui į kitas programas**, nes eksportuojant galutinį dokumentą PDF formatu SVG paveikslėliai pakeičiami rastriniais ir kokybė ženkliai suprastėja. SVG galima naudoti tik paveikslėlių ar grafikų eksportui iš Microsoft produktų.

**PDF 🤔 failų Microsoft produktuose galima tik paveikslėlių perkėlimui į kitas programas**, nes įkėlimas PDF paveikslėlių į Microsoft programas ribotas.

### LibreOffice
Naudojant LibreOffice paketą galima paprastai ir greitai paruošti paveikslėlius, bet naudojant LibreOffice įrankius yra būtina stebėti, kaip paveikslėliai keičiami, kad būtų išvengta kokybės praradimo. Verta paminėti, kad LibreOffice leidžia lanksčiai nustatyti rastrinių paveikslėlių kokybę eksportuojant PDF ar spausdinant, tad galima gauti gerus rezultatus naudojant vektorinę grafiką ir, jei reikia, rastrinę grafiką.

**EMF(GDI) - 👍 geriausias paveikslėlių formatas LibreOffice produktuose**. EMF(GDI) paveikslėlius galima eksportuoti ir importuoti į LibreOffice produktus neprarandant kokybės. Naudojant EMF formato paveikslėlius DOCX/XLSX/PPTX failuose išliks geras suderinamumas su Microsoft produktais.
> Norint panaudoti Calc diagramą, ar kitą grafiką jį galima nukopijuoti ir įdėti Writer dokumente, bet yra būtina naudoti `Įdėti kitaip > Daugiau parinkčių... > Graphic Device Interface metafile (GDI)` arba anglų k. `Paste Special > Paste Special > Graphic Device Interface metafile (GDI)`.

**SVG - 👍 geras paveikslėlių formatas LibreOffice produktuose**. SVG paveikslėlius galima eksportuoti ir importuoti į LibreOffice produktus neprarandant kokybės.

**PDF 🤔 failų LibreOffice produktuose galima tik paveikslėlių perkėlimui į kitas programas**, nes įkėlimas PDF paveikslėlių į LibreOffice programas ribotas.

### Latex, Overleaf
**Latex paprasčiausia ir geriausia yra naudoti paveikslėlius PDF formatu**👍, nors sistema palaiko daug paveikslėlių formatų. 

<a href="https://gitlab.sdu.dk/eld/live-pdf_tex-viewer"><img align="right" width=60% height=60% background="white" src="https://gitlab.sdu.dk/eld/live-pdf_tex-viewer/-/raw/master/doc/illustration.png"></a>
[Inkscape](../Programinė-įranga#inkscape) yra puiki vektorinės grafikos programa ruošti paveikslėlius, skirtus naudoti Latex dokumentuose, nes turi ne tik gerą eksportavimo į PDF funkcionalumą, bet ir papildomą galimybę, vadinamą **pdf_tex**, eksportuoti PDF brėžinius ir atskirai formules ir tekstą, kuriuos galutiniame Latex dokumente pritaikys prie dokumento šrifto ir šrifto dydžio. Darbui su sudėtingesniais paveikslėliais gali praversti šie įskiepiai:
* [TexText](https://textext.github.io/textext/) Inkscape įskiepis; 
* [Inkscape PDF+LaTeX Viewer](https://gitlab.sdu.dk/eld/live-pdf_tex-viewer)

🎞️[Mokomasis filmukas kaip naudoti Inkscape pdf_tex](https://www.youtube.com/watch?v=GaI1RdFNtA8).

### QtiPlot, SciDaVis
Galima eksportuoti grafikus EMF, SVG, PDF, TEX formatais. Failo formato pasirinkimas priklauso nuo to, kokia programa bus naudojama tolesniam redagavimui. Paveikslėlius ne saugant, o kopijuojant visada naudojamas tinkamas EMF formatas.

### OriginLab Origin
Galima eksportuoti grafikus EMF, PDF, AI formatais. Failo formato pasirinkimas priklauso nuo to, kokia programa bus naudojama tolesniam redagavimui.  Paveikslėlius ne saugant, o kopijuojant standartiškai naudojamas vidinis "Origin Graph" formatas, kuris nėra tinkamas galutiniam naudojimui. **Norint nesugadinant įdėti paveikslėlį  Word dokumente  yra būtina naudoti `Įklijuoti > Specialusis įklijavimas... > Paveikslėlis (išplėstinis metafailas)`** arba anglų k. `Paste > Paste Special... > Picture (Enhanced Metafile)`.

## Disertacijų straipsnių pagrindu ruošimas
Be anksčiau minėtų paveikslėlių formatų niuansų disertacijos straipsnių pagrindu savo į turinį įtraukia straipsnius, kurie dažniausiai prieinami PDF formatu. Į Microsoft Word ruošiamą disertaciją nėra galimybių kokybiškai įtraukti straipsnius į disertacijos turinį. Tam yra būtina naudoti išorinius įrankius.

Reikės:
* [PDF redagavimo programos](../Programinė-įranga#pdf-redagavimas) puslapių trynimui
* [Briss](../Programinė-įranga#briss) straipsnių PDF apkirpimui

Su [Briss](../Programinė-įranga#briss) reikia nukirpti straipsnių paraštes, kas nesusidėtų straipsnio ir disertacijos paraštės - bus per mažos raidės. 