### Esitatavad ülesanded:
1. Autentimine emailiga ja Facebookiga
2. AJAX kasutamine
    * Uudiste lehe laadimisel küsitakse baasist viimased (muutmise kp järgi) 6 uudist. Kui vajutada "Lae veel uudiseid" nuppu või kerida lehekülje alla, saadetakse serverile AJAX päring järgmise 6 uudise saamiseks ning vastus kuvatakse kasutajale ilma lehekülge uuesti laadimata.
3. Andmete surumine
    * Uudiste lehe vaatamisel saadetakse serverile AJAX päring, mis küsib, kas uusi uudiseid on baasi lisatud. Kui tuleb vastus, siis lisatakse see uudiste algusesse ning saadetakse sama päring uuest (uue muutmise kuupäevaga). Päringut hoitakse serveris aktiivsena ~15 sekundit. Kui selle aja jooksul uudiste tabelisse kirjeid lisandunud pole, siis saadetakse browserile (JS päringule) tühi vastus.
4. Autoriseerimine (st. ainult "meldinutele" kättesaadav funktsionaalsus ja sisu) 
5. Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati) 

### Muud
* Kui tundub, et mõni lisatud funktsionaalsus ei tööta, tuleks puhastada _cache_. Browserid kipuvad JS ja CSS faile mitte uuendama. Töötab ka see, kui avada leht _private mode's_. Lisaks tundub, et Shift+F5 sunnib ka _cache_ uuendama.