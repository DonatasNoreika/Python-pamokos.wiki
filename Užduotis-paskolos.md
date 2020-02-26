## Sukurti programą, kuri:
* Leistų vartotojui įvesti norimos paskolos sumą, palūkanas, terminą
* Užklausus atspausdintų įvestos paskolos duomenis, bendrą palūkanų ir sumos, kurią iš viso reikės gražinti, sumą
* Užklausus atspausdintų visų prieš tai įvestų užklausų informaciją
* Užklausus atspausdintų detalų paskutinės paskolos mokėjimo grafiką (lentelę)

## Galima programos struktūra:
* Klasė Paskolos, kuriame saugomas paskolų sąrašas, tame pačiame faile galima sudėti ir vartotojo įvedimo logiką
* Klasė Paskola su savybėmis suma, terminas, palūkanos
* Joje yra metodas paskolos_informacija(), kuris parodo paskolos informaciją (suma, terminas, palūkanos), mokėtinų palūkanų sumą bei bendrą mokėtiną sumą
* Joje yra metodas mokejimo_grafikas(), kuris parodo visą mokėjimo grafiko informaciją (lentelę)

## Paskolos mokėjimo grafiko skaičiavimo logika:
* Iš vartotojo pasiimame: sumą, terminą ir palūkanų normą (procentais)
* Gražintina suma (stabili, mokama kas mėn.) paskaičiuojama vartotojo įvestą sumą padalinus iš termino (mėnesių).
* Gražintina suma (stabili, mokama kas mėn.) paskaičiuojama vartotojo įvestą sumą padalinus iš termino (mėnesių).
* Mėnesio likutis paskaičiuojamas kiekvieną mėnesį atimant iš likučio gražintiną sumą
* Priskaičiuotos palūkanos paskaičiuojamos pagal tokią formulę: mėnesio likutis * vartotojo palūkanų norma / 12
* Bendra mokėtina suma paskaičiuojama prie mėnesio likučio pridėjus priskaičiuotas palūkanas

![https://github.com/DonatasNoreika/Python-pamokos/blob/master/paskolos_grafiko_pavyzdys.jpg](https://github.com/DonatasNoreika/Python-pamokos/blob/master/paskolos_grafiko_pavyzdys.jpg)