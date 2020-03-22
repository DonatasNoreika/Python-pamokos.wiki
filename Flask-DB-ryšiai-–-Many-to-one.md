# Many to one ryšio įgyvendinimas su Flask

## Sqlalchemy dalis:

Vienas tėvas gali turėti vieną vaiką. Vaikas gali turėti kelis tėvus.
Šiam ryšiai tėvo klasėje sukuriamas vaiko id (foreign key) ir vaiko objektas (relationship laukas). Iš vaiko pusės ryšio laukai nebūtini.

```python
class Tevas(db.Model):
    __tablename__ = "tevas"
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
    vaikas_id = db.Column(db.Integer, db.ForeignKey("vaikas.id"))
    vaikas = db.relationship("Vaikas")


class Vaikas(db.Model):
    __tablename__ = "vaikas"
    id = db.Column(db.Integer, primary_key=True)
    vardas = db.Column("Vardas", db.String)
    pavarde = db.Column("Pavardė", db.String)
```

## Formos python failas:

Tam, kad tėvo formoje galėtume turėti pasirenkamą vaiko lauką, turime panaudoti QuerySelectField lauką. Atkreipkite dėmesį, kad jį reikia importuoti iš wtforms_sqlalchemy.fields, o ne wtforms. Šio lauko parametruose turime nurodyti query_factory=, kuriam sukuriame specialią funkciją su gražinta vaikų užklausa (Vaikas.query, priekyje pridėtas app, nes importuotas visas app failas, kad pasiektume vaiko ir tėvo objektus).

```python
from flask_wtf import FlaskForm
from wtforms import StringField, SubmitField
from wtforms.validators import DataRequired
from wtforms_sqlalchemy.fields import QuerySelectField
import app

def vaikas_query():
    return app.Vaikas.query

class TevasForm(FlaskForm):
    vardas = StringField('Numeris', [DataRequired()])
    pavarde = StringField('Pavardė', [DataRequired()])
    vaikas = QuerySelectField(query_factory=vaikas_query, allow_blank=True, get_label="vardas", get_pk=lambda obj: str(obj))
    submit = SubmitField('Įvesti')


class VaikasForm(FlaskForm):
    vardas = StringField('Numeris', [DataRequired()])
    pavarde = StringField('Pavardė', [DataRequired()])
    submit = SubmitField('Įvesti')
```

## Pilnas kodas:

[flask-tevas-vaikas](https://github.com/DonatasNoreika/flask-tevas-vaikas)