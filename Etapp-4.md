### Esitatavad ülesanded:
1. Autentimine Google accountiga
    * blablaa
2. Meldimise (log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati) 
    * blabla
3. Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu) 
    * blabla
4. AJAX viited (bookmarks)<br>
    Tehtud kaks erinevat lahendust:
    * Uudiste lehel kasutatud **window.onhashchange** meetodit. Kui **hash** väärtus muutub, siis kuvatakse sobiv element (teised peidetakse). Samuti kontrollitakse **hash** väärtust lehe laadimisel (s.t. otselingid töötavad ka).
    * Grupid lehel on kasutatud **history.pushState** meetodit, et mingi grupi lingil vajutades muuta URL'i ning meelde jätta muudetud elementi (**#content-col-grupid**). Edasi/tagasi nuppude tugi on tehtud **window.onpopstate** meetodiga - lihtsalt asendatakse elemendi sisu meeles olnud elemendiga. Uue sisu laadimiseks ning otselingi korral kasutatakse AJAX päringut.

Koodi seis Githubis: x

### Muud
* ???

