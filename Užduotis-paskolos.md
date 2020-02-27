# 1 etapas

## Sukurti programą, kuri:
* Leistų vartotojui įvesti norimos paskolos sumą, palūkanas, terminą
* Užklausus atspausdintų įvestos norimos paskolos duomenis, bendrą palūkanų ir sumos, kurią iš viso reikės gražinti, sumą
* Užklausus atspausdintų visų prieš tai įvestų užklausų informaciją
* Užklausus atspausdintų detalų paskutinės paskolos mokėjimo grafiką (lentelę)

## Galima vartotojo meniu struktūra:


## Galima programos struktūra:
* Klasė Paskolos, kuriame saugomas paskolų sąrašas, tame pačiame faile galima sudėti ir vartotojo įvedimo logiką
* Klasė Paskola su savybėmis suma, terminas, palūkanos
* Joje yra metodas paskolos_informacija(), kuris parodo paskolos informaciją (suma, terminas, palūkanos), mokėtinų palūkanų sumą bei bendrą mokėtiną sumą
* Joje yra metodas mokejimo_grafikas(), kuris parodo visą mokėjimo grafiko informaciją (lentelę)

## Paskolos mokėjimo grafiko skaičiavimo logika:
* Iš vartotojo pasiimame: sumą, terminą ir palūkanų normą (procentais)
* Gražintina stabili mėnesio suma paskaičiuojama bendrą paskolos sumą padalinus iš termino (mėnesių).
* Mėnesio likutis paskaičiuojamas iš mėnesio gražintinos sumos atimant gražintiną sumą
* Mėnesio palūkanos paskaičiuojamos pagal tokią formulę:
((mėnesio likutis * palūkanos) / mėnesio įmokos ) / 12 (nes nurodomos metinės palūkanos)
* Mėnesio bendra mokėtina suma paskaičiuojama prie mėnesio likučio pridėjus priskaičiuotas palūkanas

![https://github.com/DonatasNoreika/Python-pamokos/blob/master/paskolos_grafiko_pavyzdys.jpg](https://github.com/DonatasNoreika/Python-pamokos/blob/master/paskolos_grafiko_pavyzdys.jpg)