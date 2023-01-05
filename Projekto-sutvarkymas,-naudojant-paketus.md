# Projekto sutvarkymas, naudojant paketus

* Kad išvengtumėme netvarkos Flask projekte, galima kodą išskirstyti į atskirus failus pagal paskirtį. Taip pat panaudoti paketus, siekant sutvarkyti importavimo problemas.

* Paketas - tai katalogas, esantis projekte, turinti __init__.py failą. Jame dedame visus importus ir pagrindinius procesus, naudojamus visuose kituose failuose.

* Programoje rekomenduojama visus failus sudėti į vieną paketą su programos pavadinimu. Išorėje palikti tik paleidžiamąjį failą (ten dedamas Flask paleidimas) ir jį pervardinti, pavyzdžiui į run py.

## Projekto dalis rekomenduojama išskirstyti į tokias atskiras dalis (failus):
* __init__.py faile kviečiame visus importus, kurie bus bendrai naudojami projekte. Taip pat Flask programos inicijavimas. Atkreipkite dėmesį, kad kai kuriuos importus reikia dėti po app ar db inicijavimo, kad nevyktų konfliktų.
* forms.py - čia laikome viską, kas susiję su formomis (flask_wtf)
* models.py - šiame faile saugome modelius - sqlalchemy klases
* routes.py - čia keliauja visos Flask funkcijos (su @app.route rekoratoriais ir panašios).

[Sutvarkyto biudžeto projekto pavyzdys](https://github.com/DonatasNoreika/biudzetas_20200402)

# Užduotis
Sutvarkyti savo biudžeto projektą pagal šioje paskaitoje pateiktas rekomendacijas. Tą patį vertą padaryti ir su egzaminavimo programa.