# Kaip į svetainę įdėti automatinį admin puslapį

```python
from flask_admin import Admin
from flask_admin.contrib.sqla import ModelView

class ManoModelView(ModelView):
    def is_accessible(self):
        return current_user.is_authenticated and current_user.el_pastas == "el@pastas.lt"

admin = Admin(app)
admin.add_view(ModelView(Irasas, db.session))
admin.add_view(ManoModelView(Vartotojas, db.session))
```
Paaiškinimai:
* Importuojame Admin ir ModelView objektus iš flask_admin modulio
* Inicijuojame Admin objektą ir priskiriame app.
* Administratoriui priskiriame norimus administruoti sqlalchemy objektus. Pirmu atveju daromas paprastas priskyrimas, antru – priskirta paveldėtas ManoModelView objektas ir jame perrašomas is_accesisible metodas taip, kad puslapis būtų rodomas tik tuo atveju, kai vartotojas prisijungęs ir jo el. pašto adresas yra el@pastas.lt (jį galima pakeisti).

## Įrašų puslapiavimas svetainėje
