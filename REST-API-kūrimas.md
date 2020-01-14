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

### Sukurto REST API panaudojimo kodas

```python
import requests
import json

payload = {'vardas': 'Donatas', 'pavarde': 'Noreika', 'amzius': 2000}
r = requests.post('http://127.0.0.1:5000/', json=payload)
dictionary = json.loads(r.text)
print(dictionary)

# {'you sent': {'amzius': 2000, 'pavarde': 'Noreika', 'vardas': 'Donatas'}}
```



