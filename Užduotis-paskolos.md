# 1 etapas

## Sukurti programą, kuri:
* Leistų vartotojui įvesti norimos paskolos sumą, palūkanas, terminą
* Užklausus atspausdintų įvestos norimos paskolos duomenis, bendrą palūkanų sumą bei bendrą gražintiną sumą
* Užklausus atspausdintų detalų paskutinės paskolos mokėjimo grafiką (lentelę)
* Užklausus atspausdintų visų prieš tai įvestų užklausų informaciją

## Galima vartotojo meniu struktūra:
1. Įvesti paskolos duomenis
2. Parodyti paskolos informaciją
3. Parodyti paskolos mokėjimo grafiką
4. Parodyti visas įvestas paskolas

## Galima programos struktūra:
* Klasė main, kurioje yra viso bendravimo su vartotoju logika
* Klasė Paskolos, kurioje saugomas visų įvestų paskolų sąrašas ir reikalingi metodai (pvz., kviečiami vartotojo iš main)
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

# 1 etapas