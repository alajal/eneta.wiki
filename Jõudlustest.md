Jõudlustesti läbiviimiseks kasutasime [http://loadimpact.com/](http://loadimpact.com/).

### Pealeht: 50 kasutajat 5 minuti jooksul
Alustatakse 1 kasutajaga ning iga 6 sekundi tagant lisandub üks aktiivne kasutaja (_Vitual User_ **VU**).
![50 users over 5 minutes](https://github.com/alajal/eneta/blob/master/tests/stress_test/test1_users_loadTime.PNG)
![average load times](https://github.com/alajal/eneta/blob/master/tests/stress_test/test1_avg_load_times.PNG)

Nagu näha, jääb keskmine lehekülje laadimise aeg ühe sekundi piiridesse. Peamiseks mõjutajateks paistavad olema _bootstrap.css_ ning _jquery-2.1.3.js_, mis on ka üsna oodatav, kuna mahu poolest on need failid oluliselt mahukamad kui muud laaditavad failid.<br>
Jooniselt on samuti näha kaks hetke, kus lehekülje laadimise aeg pikeneb oluliselt (2-3 korda). Selgitust sellele anda on väga keeruline, kuna üheski muus näitajas taolist anomaaliat ei esine. Pikem laadimise aeg on aeg-ajalt tuntav ka ise lehekülge kasutades - seega ei tundu, et siin oleks mingi seos kasutajate arvuga või koormusega.

![50 users 5 mins](https://github.com/alajal/eneta/blob/master/tests/stress_test/testt1_requests_connections.PNG)