## Baigiamojo darbo užduotis: Tinklaraštis

Naudojantis Django framework'u sukurti tinklaraštį, kuris:
1. Admin puslapyje (pradžioje) leistų įvesti straipsnius. Jie turėtų pavadinimą, autorių (ryšys su User), laiką (automatiškai nustatomą) ir tekstą.
2. Teksto įvedimui panaudoti TinyMCE paketą, kad įraše būtų leidžiamas įrašyti ir atvaizduoti ne tik tekstas, bet ir  informacija html formatu.
3. Sukurti puslapį, kuriame būtų atvaizduojami tinklaraščio įrašai. Naujausi būtų atvaizduojami viršuje. 
4. Įrašai turi būti puslapiuojami.
5. Pridėti Django pamokose išmoktas vartotojų valdymo funkcijas (login puslapį, registraciją, slaptažodžio keitimą ir t.t.).
6. Padaryti, kad prisijungusiam vartotojui būtų leista kurti straipsnius (pvz. per CreateView).
7. Padaryti, kad prisijungusiam vartotojui būtų leista redaguoti ir trinti savo (!) straipsnius (pvz. per UpdateView ir DeleteView).
8. Padaryti, kad prisijungusiam vartotojui leistų prie straipsnio parašyti komentarą. Komentaras turi turėti vartotoją (ryšys su User), el. paštą (nebūtina), laiką ir tekstą.
9. Padaryti, kad vartotojui leistų trinti ir redaguoti savo komentarus.
10. Papildomai: Padaryti, kad prie kiekvieno straipsnio būtų matomas komentarų kiekis (parašyti atitinkamą @property metodą).
11. Papildomai: Padaryti, kad straipsnių sąraše būtų matomos tik straipsnių santraukos (pvz. 2 eilučių) ir nuoroda "Skaityti daugiau". Ją paspaudus, būtų nukreipiama į pilną straipsnio aprašymą (DetailView).
12. Papildomai: padaryti vertimus (puslapis turėtų būti dvejomis kalbomis, pvz. anglų, lietuvių). Padaryti kalbos perjungimo mygtuką.
***

## Vertinimo kriterijai
* Užduoties įgyvendinimas (išbaigtumas)
* Kodo kokybė
* Vartotojo sąsajos (ne admin puslapio) patogumas, "švarumas", intuityvumas
* Dizainas (išvaizda) nevertinamas, bet gali duoti papildomų taškų

## Pateikimas įvertinimui (per git)
* Pateikti savo programos git repozitorijos nuorodą (įdėti ją į užduotį (assignments) kaip visada).
* Įtraukite duomenų bazę su darbiniais duomenimis (demo), kad man nereikėtų jų suvedinėti.
* Įtraukite requirements.txt failą.
* Pasistenkite nepalikti jautrių duomenų (secret code, email nustatytų ir t.t.)
* Jei su git kažkas nepavyksta, kreipkitės į mane. Sutarsime, kaip kitaip perduoti programą.