# 1 etapas:
Sukurti programą, kuri leistų vartotojui:
* Įvesti savo pajamas ir išlaidas (per konsolę)
* Peržiūrėti savo balansą
* Peržiūrėti visų pajamų ir išlaidų ataskaitą

Programos reikalavimai:
* Turi būti sukurtos klasės: _Biudzetas_, _PajamuIrasas_, _IslaiduIrasas_, failas _main_
* Klasėje _Biudzetas_ turi būti sąrašai _pajamos_ ir _islaidos_ (gali būti static, ne __init__ metode), kuriuose atitinkamai būtų saugomi pajamų (_PajamuIrasas_) ir išlaidų (_IslaiduIrasas_) objektai.
* Klasėje _Biudzetas_ turi būti metodai _ivesti_pajamas_ ir _ivesti_islaidas_, kuriuos iškvietus atitinkamai būti sukuriami objektai su vartotojo įvestais duomenimis ir įdėti į atitinkamą sąrašą (pajamų ar išlaidų).
* Klasėje _Biudzetas_ turi būti metodas _gauti_balansa_, kuris atitinkamai gražintų dabartinį sąskaitos balansą. Taip pat metodas _gauti_ataskaita_, kurį iškvietus, būtų atspausdinti visų pajamų ir išlaidų įrašai: _data_, jų tipas (pajamos ar išlaidos, _suma_, _kategorija_.
* Klasės _PajamuIrasas_ ir _IslaiduIrasas_ turi savybes _suma_ ir _kategorija_, taip pat _data_, kuri automatiškai išsaugo įrašo sukūrimo datą ir laiką.
* Faile _main_ pradžioje galima kurti objektus ir kviesti metodus (įvesti pajamas bei išlaidas, rodyti balansą ar ataskaitą). Galiausiai _main_ faile turėtų atsirasti visa logika, susijusi su vartotojo meniu ir jo duomenų suvedimu.
* Pajamos ir išlaidos kol kas niekur fiziškai nesaugoma, todėl uždarius programą, turės būti sukuriami iš naujo.

# 2 etapas:
* Sukurti tėvinę klasę _Irasas_, kurioje būtų savybės _suma_ ir _kategorija_, iš kurios klasės _PajamuIrasas_ ir _IslaiduIrasas_ paveldėtų visas savybes.
* Perdaryti klasę _Biudzetas_ taip, kad vietoje dviejų sąrašų _pajamos_ ir _islaidos_ būtų naudojamas vienas – _zurnalas_, kuriame būtų saugomi tiek pajamų, tiek išlaidų objektai.
* Atitinkamai perdaryti klasės _Biudzetas_ metodus _gauti_balansa_ ir _gauti_ataskaita_ kad pasiėmus įrašą iš žurnalo, atpažintų, ar tai yra pajamos ar išlaidos (pvz., panaudojus isinstance() metodą) ir atitinkamai atliktų veiksmus.  
* Į klasę _PajamuIrasas_ papildomai pridėti savybes _siuntejas_ ir _papildoma_informacija_, kurias vartotojas galėtų įrašyti.
* Į klasę _PajamuIrasas_ papildomai pridėti savybes _atsiskaitymo_budas_ ir _isigyta_preke_paslauga_, kurias vartotojas galėtų įrašyti.

# 3 etapas:
* Padaryti, kad vartotojui būtų leista ištrinti norimą pajamų ar išlaidų įrašą.
* Padaryti, kad vartotojui būtų leista paredaguoti norimą pajamų ar išlaidų įrašą.
* Tam rekomenduojama kiekvienam pajamų ar išlaidų įrašui sukurti unikalų ID (kurį nurodžius būtų redaguojamas ar trinamas įrašas). Jį galima būtų kurti panaudojant statinį, su kiekvieno objekto sukūrimu vienetu padidinamu klasės kintamuoju.

# 4 etapas:
* Padaryti validaciją vartotojo įvedamiems duomenims. Pvz, vietoje sumos įvedus žodį, programa ne lūžtų, o paprašytų dar kartą įvesti duomenis teisingai. Galima panaudoti Regex, Try/Except, get/set metodus ir kt.
* Padaryti, kad pajamų ir išlaidų žurnalas uždarius programą ne dingtų, o būtų išsaugotas faile, ir kitą kartą būtų automatiškai atidarytas. Tam galima panaudoti Pickle, csv/txt failus, duomenų bazes, JSON ar kitokias struktūras. Į failą greičiausiai teks saugoti ir kiekvieno įrašo ID.
* Padaryti naują meniu punktą, kurį pasirinkus būtų išvalyti visi programos duomenys (visi pajamų ir išlaidų įrašai).

# Papildomai:
* Visiems programos metodams sukurti UNIT testus
* Sukurti programos logerį/logerius
* Sukurti grafinę vartotojo sąsają (su Tkinter, Flask, ar dar kuo)
* Padaryti, kad balansui pasiekus minusą, būtų išsiunčiamas perspėjimo el. laiškas nurodytu adresu