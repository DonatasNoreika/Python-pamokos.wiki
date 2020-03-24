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

