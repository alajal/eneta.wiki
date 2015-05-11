Jõudlustesti läbiviimiseks kasutasime [http://loadimpact.com/](http://loadimpact.com/).

## Pealeht: 50 kasutajat 5 minuti jooksul
Alustatakse 1 kasutajaga ning iga 6 sekundi tagant lisandub üks aktiivne kasutaja (_Vitual User_ **VU**). Iga kasutaja üritab laadida lehte ja kõiki vajalikke ressursse ning siis ootab juhusliku aja (20-40 sekundit).
![50 users over 5 minutes](https://github.com/alajal/eneta/blob/master/tests/stress_test/test1_users_loadTime.PNG)
![average load times](https://github.com/alajal/eneta/blob/master/tests/stress_test/test1_avg_load_times.PNG)

Nagu näha, jääb keskmine lehekülje laadimise aeg ühe sekundi piiridesse. Peamiseks mõjutajateks paistavad olema _bootstrap.css_ ning _jquery-2.1.3.js_, mis on ka üsna oodatav, kuna mahu poolest on need failid oluliselt mahukamad kui muud laaditavad failid.<br>
Jooniselt on samuti näha kaks hetke, kus lehekülje laadimise aeg pikeneb oluliselt (2-3 korda). Selgitust sellele anda on väga keeruline, kuna üheski muus näitajas taolist anomaaliat ei esine. Pikem laadimise aeg on aeg-ajalt tuntav ka ise lehekülge kasutades - seega ei tundu, et siin oleks mingi seos kasutajate arvuga või koormusega.

![50 users 5 mins](https://github.com/alajal/eneta/blob/master/tests/stress_test/test1_requests_connections.PNG)

Iga lisandunud kasutaja lisas umbes 4 aktiivset ühendust ning 0.25 päringut sekundis. Kasutajate/ühenduste arv ei mõjutanud õnnestunud päringute arvu - testi jooksul ebaõnnestunud päringuid ei esinenud.

### Optimeerimine
Eemaldasin _bootstrap.css_, mida otseselt vaja ei ole. Samuti eemaldasin _reverseAjax_ päringu, mis igat ühendust koormas regulaarse serveri päringuga.

![](https://github.com/alajal/eneta/blob/master/tests/stress_test/test2_users_loadTime.PNG)
Optimeerimine erilist tulemust ei andnud (küllap erinevaid faile laetakse paralleelselt ning _bootstrap.css_ eemaldamisest kasu ei olnud). Anomaaliad esinesid küll väiksemal määral, aga see võib olla ka juhus.<br>
Ülejäänud näitajad jäid samuti väga sarnaseks esimese testiga.

## Kõik lehed: 50 kasutajat 5 minuti jooksul
Lisaks tegime testi, kus iga kasutaja üritab laadida kõik lehed (v.a. õppimiseks) ning seejärel ootab 10 sekundit. Kasutajate lisandumine jäi samaks, kui esimeses testis.<br>
Tulemus on väga analoogiline - keskmine aeg lihtsalt pikenes, kuna oli vaja mitu lehte laadida. Väikesed anomaaliad endiselt sees, aga vähemasti 50 kasutajaga probleeme ei tundu olevat.
![test3](https://github.com/alajal/eneta/blob/master/tests/stress_test/test3_users_loadTime.PNG)