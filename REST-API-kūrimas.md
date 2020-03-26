### REST API kūrimo kodas

```python
from flask import Flask, jsonify, request
from calendar import isleap

app = Flask(__name__)

@app.route("/", methods=['GET', 'POST'])
def index():
    if (request.method == 'POST'):
        some_json = request.get_json()
        return jsonify({'you sent': some_json})
    else:
        return jsonify({'about': 'Hello World'})

@app.route("/keliamieji/<int:metai>", methods=['GET'])
def keliamieji(metai):
    if isleap(metai):
        return jsonify({'result': "Keliamieji"})
    else:
        return jsonify({'result': "NE Keliamieji"})

if __name__ == '__main__':
    app.run()
```
## REST API kūrimo kodas (antras būdas panaudojant flask_restful)

```python
from flask import Flask, request
from flask_restful import Resource, Api
from calendar import isleap

app = Flask(__name__)
api = Api(app)

class HelloWorld(Resource):
    def get(self):
        return{'about' :'Hello world!'}

    def post(self):
        some_json = request.get_json()
        return {'you sent': some_json}, 201

class Keliamieji(Resource):
    def get(self, metai):
        if isleap(metai):
            return {'result': "Keliamieji"}
        else:
            return {'result': "NE Keliamieji"}

api.add_resource(HelloWorld, '/')
api.add_resource(Keliamieji, '/keliamieji/<int:metai>')

if __name__ == '__main__':
    app.run(debug=True)
```
## Sukurto REST API panaudojimo kodas

```python
import requests
import json

payload = {'vardas': 'Donatas', 'pavarde': 'Noreika', 'amzius': 2000}
r = requests.post('http://127.0.0.1:5000/', json=payload)
dictionary = json.loads(r.text)
print(dictionary)

# {'you sent': {'amzius': 2000, 'pavarde': 'Noreika', 'vardas': 'Donatas'}}
```
```python
import requests
import json

r2 = requests.get('http://127.0.0.1:5000/keliamieji/2100')
dictionary2 = json.loads(r2.text)
print(dictionary2['result'])

# NE Keliamieji
```

## REST API su duomenų baze kūrimas

```python
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow
import os

basedir = os.path.abspath(os.path.dirname(__file__))
app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + os.path.join(basedir, 'to_do.db')
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
db = SQLAlchemy(app)
ma = Marshmallow(app)

# DB objektas
class Uzduotis(db.Model):
    __tablename__ = 'uzduotis'
    id = db.Column(db.Integer, primary_key=True)
    pavadinimas = db.Column("Pavadinimas", db.String)
    atlikta = db.Column("Atlikta", db.Boolean)

# Užduoties schema
class UzduotisSchema(ma.Schema):
    class Meta:
        fields = ('id', 'pavadinimas', 'atlikta')

uzduotis_schema = UzduotisSchema()
uzduotys_schema = UzduotisSchema(many=True)


# Crud
@app.route('/uzduotis', methods=['POST'])
def prideti_uzduoti():
    db.create_all()
    pavadinimas = request.json['pavadinimas']
    atlikta = request.json['atlikta']
    nauja_uzduotis = Uzduotis(pavadinimas=pavadinimas, atlikta=atlikta)
    db.session.add(nauja_uzduotis)
    db.session.commit()
    return uzduotis_schema.jsonify(nauja_uzduotis)

# cRud
@app.route('/uzduotis', methods=['GET'])
def gauti_visas_uzduotis():
    visos_uzduotys = Uzduotis.query.all()
    rezultatas = uzduotys_schema.dump(visos_uzduotys)
    return jsonify(rezultatas)

# cRud
@app.route('/uzduotis/<id>', methods=['GET'])
def gauti_uzduoti(id):
    uzduotis = Uzduotis.query.get(id)
    return uzduotis_schema.jsonify(uzduotis)

# crUd
@app.route('/uzduotis/<id>', methods=['PUT'])
def pakeisti_uzduoti(id):
    uzduotis = Uzduotis.query.get(id)
    uzduotis.pavadinimas = request.json['pavadinimas']
    uzduotis.atlikta = request.json['atlikta']
    db.session.commit()
    return uzduotis_schema.jsonify(uzduotis)

# cruD
@app.route('/uzduotis/<id>', methods=['DELETE'])
def istrinti_uzduoti(id):
    uzduotis = Uzduotis.query.get(id)
    db.session.delete(uzduotis)
    db.session.commit()
    return uzduotis_schema.jsonify(uzduotis)

if __name__ == '__main__':
    app.run(host='127.0.0.1', port=8000, debug=True)
    db.create_all()
```

## Traukiame duomenis iš API su DB

Įrašome užduotį:
```python
nauja_uzduotis = {
    "pavadinimas": "Išplauti indus",
    "atlikta": False
}

r = requests.post('http://127.0.0.1:8000/uzduotis', json=nauja_uzduotis)
print(json.loads(r.text))
```

Nuskaitome visas užduotis:
```python
r = requests.get('http://127.0.0.1:8000/uzduotis')
print(json.loads(r.text))
```

Nuskaitome vieną užduotį:
```python
r = requests.get('http://127.0.0.1:8000/uzduotis/2')
print(json.loads(r.text))
```

Pakeičiame vieną užduotį:
```python
nauja_uzduotis = {
    "pavadinimas": "Išplauti grindis",
    "atlikta": False
}

r = requests.put('http://127.0.0.1:8000/uzduotis/2', json=nauja_uzduotis)
print(json.loads(r.text))
```

Ištriname užduotį:
```python
r = requests.delete('http://127.0.0.1:8000/uzduotis/1')
print(json.loads(r.text))
```

# Užduotis
Sukurti Flask API programą, kuri:
* Per API (padavus JSON duomenis) leistų įvesti prekę į duomenų bazę (jos formavimui panaudoti sqlalchemy ORM).
* Prekė turi turėti id, pavadinimą, kainą ir kiekį
* Per API leistų peržiūrėti visas įvestas prekes
* Per API leistų peržiūrėti vieną konkrečią prekę
* Per API leistų pakoreguoti prekę
* Per API leistų ištrinti prekę
* Paleisti sukurta Flask API programą
* Sukurti kitą Python programą (API klientą), kuris jungtųsi prie anksčiau sukurti prekių API ir leistų per naršyklę pridėti prekes, jas peržiūrėti, paredaguoti, ištrinti ir t.t. Pati kliento programa neturi saugoti jokių duomenų (DB nereikalinga).

# Atsakymas

[Prekių API (serverio programa)](https://github.com/DonatasNoreika/api_kurimas_atlikta_uzduotis)

[Prekių API kliento programa](https://github.com/DonatasNoreika/api_kliento_programa_uzduotis)