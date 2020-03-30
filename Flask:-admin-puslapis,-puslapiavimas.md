# Kaip į svetainę įdėti automatinį admin puslapį

```python
from flask_admin import Admin
from flask_admin.contrib.sqla import ModelView

class ManoModelView(ModelView):
    def is_accessible(self):
        return current_user.is_authenticated and current_user.el_pastas == "donoras@gmail.com"

admin = Admin(app)
admin.add_view(ManoModelView(Vartotojas, db.session))
```
Paaiškinimai:
* 