# 1 etapas:
Sukurti programą, kuri:
* Leistų vartotojui įvesti norimos paskolos sumą, palūkanas, terminą
* Užklausus atspausdintų įvestos paskolos duomenis, bendrą palūkanų ir sumos, kurią iš viso reikės gražinti, sumą
* Užklausus atspausdintų visų prieš tai įvestų užklausų informaciją
* Užklausus atspausdintų detalų paskutinės paskolos mokėjimo grafiką (lentelę)

Galima programos struktūra:
* Klasė Paskolos, kuriame saugomas paskolų sąrašas, tame pačiame faile galima sudėti ir vartotojo įvedimo logiką
* Klasė Paskola su savybėmis suma, terminas, palūkanos
* Joje yra metodas paskolos_informacija(), kuris parodo paskolos informaciją (suma, terminas, palūkanos), mokėtinų palūkanų sumą bei bendrą mokėtiną sumą
* Joje yra metodas mokejimo_grafikas(), kuris parodo visą mokėjimo grafiko informaciją (lentelę)
