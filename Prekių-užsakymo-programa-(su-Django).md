Pagal [ORM 2 užduotį](https://github.com/robotautas/kursas/wiki/ORM-2-u%C5%BEduotis) sukurti Django programą (svetainę), kuri per **administratoriaus puslapį** (be frontend puslapių, tik prisijungus su admin vartotoju):

* Leistų pridėti (ištrinti, redaguoti) vartotojus ir juos peržiūrėti.
* Leistų pridėti (ištrinti, redaguoti) produktus ir juos peržiūrėti.
* Leistų pridėti (ištrinti, redaguoti) užsakymus ir juos peržiūrėti.
* Į norimą užsakymą leistų pridėti (ištrinti, redaguoti) prekes ir jų kiekius (eilutėmis). Geriausia, kad tai būtų atvaizduojama pačiame užsakyme (inlines).
* Programą išsaugoti GIT repozitorijoje ir pateikti nuorodą dėstytojui (geriausia - per užduoties (assignments) nuorodą).

![](https://raw.githubusercontent.com/robotautas/kursas/master/DB/db4/uzduotis.png)

## Papildomai (nebūtina):
Padaryti url, view'us ir frontend (html) puslapius:
* Leidžiančius pridėti (ištrinti redaguoti) produktus, užsakymus.
* Leidžiančius pridėti užsakymo eilutes (prekes, jų kiekius)
* Kiekvienoje užsakymo eilutėje būtų paskaičiuojama eilutės suma (prekės kaina * kiekis)
* Kiekviename užsakyme būtų paskaičuojama bendra užsakymo suma (pagal įvestas eilutes)
* Leistų pakeisti užsakymo statusą.
* Padaryti vartotojų registraciją, prisijungimus, rodyti tik prisijungusiam vartotojui priskirtus užsakymus ir jų informaciją.