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



## Pilnas kodas:

[flask-tevas-vaikas](https://github.com/DonatasNoreika/flask-tevas-vaikas)