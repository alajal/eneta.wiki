Testide läbiviimiseks kasutasime [Selenium IDE](http://www.seleniumhq.org/) tarkvara.<br>
Kõikide testide järel taastatakse esialgne olukord - vähemasti eeldusel, et testid õnnestuvad.
Tulenevalt tehnilistest piirangutest, jagasime testid kaheks:

1. **Sisselogitud kasutajaga testid<br>**
Enne testide käivitamist sisse logida kasutajaga:
  * user: eneta.tester@gmail.com
  * passwd: 9OfqZ1O68xqixgwiafWf<br>
Tuleks alla laadida testid automaattestide [kataloogist](https://github.com/alajal/eneta/tree/master/tests/auto_test).

  **Lin_verify_username_name**<br>
Kontrollime, kas _profiili_ lehel kuvatakse õigest kasutajanimi ning nimi.

  **Lin_add_news**<br>
Lisame testkasutajaga uudise ning kontrollime, kas see uudis kuvatakse õigete parameetritega pealehel. Seejärel kustutame ning kontrollime, kas kustutatud.

  **Lin_news_statistics**<br>
Lisame testkasutajaga kaks uudist ning kontrollime, kas uudiste statistika lehel kuvatakse see õigesti.

  **Lin_add_blog**<br>
Lisame testkasutajaga blogi "testblog". Veendume, et lisatud blogi kuvatakse blogide nimekirjas. Seejärel kustutame loodud blogi, veendume, et blogi enam ei ole nimekirjas.

  **Lin_add_blogentry**<br>
Lisame testkasutajaga blogi "testblog". Lisame sellesse blogisse postituse sisuga "test". Navigeerime selle blogi kuvamise peale. Veendume, et kuvatakse postitus sisuga "test". Kustutame postituse, veendume, et seda postitust enam ei eksisteeri.

  **Lin_add_event**<br>
Enne testimist veenduda, et ei oleks olemas üritust nimega "Proov1". Navigeerime ürituste menüü valikusse. Valime "Sisesta üritusi". Loome uue ürituse, mille submittimisel, suunatakse tagasi ürituste pealehele ning uut lisatud uudist on näha kõikide uudiste all. 

  **Lin_change_event**<br>
Enne testimist veenduda, et ei oleks olemas üritust nimega "peo_proov" ja "peo_proov_muudetud". Lisame uue ürituse. Näeme uut üritust nimega "peo_proov" ürituste pealehel. Muudame antud ürituse nime, selleks vajutame lingile "Muuda üritust". Muudame pealkirjaks "peo_proov_muudetud", submittimisel on näha muudetud pealkirjaga uudist.

2. **Mitte sisselogitud kasutajaga testid<br>**
Enne testide jooksutamist veenduda, et poleks sisse logitud. Automaattestide kataloogist laadida _Logged_Out_test_suite_ Selenium IDE'sse.

  **Lout_profile_message**<br>
Laeme pealehe ning veendume, et profiili elemendi all kuvatakse õige veateade.

  **Lout_grupid_back**<br>
Laeme grupid lehe, vajutame erinevate gruppide linkidel ning seejärel _back_ nuppu. Kontrollime, kas kuvatakse oodatud grupid infot. Lisaks kontrollime otselinki ühele konkreetsele grupile. Testib AJAX linke.

  **Lout_blogi_lingid**<br>
Eeldus, et vähemasit kaks blogi on nimekirjas.<br>
Laeme blogide lehe, vajutame esimese blogi lingile, kontrollime, kas kuvatakse õige blogi. Vajutame teise blogi lingile, kontrollime uuesti. Seejärel vajutame _back_ nuppu ning kontrollime, kas kuvatakse esimene blogi uuesti.