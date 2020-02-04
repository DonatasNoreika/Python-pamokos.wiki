Flask yra populiariausias python'o microframework'as. Jeigu projektas nėra labai didelis, arba tiesiog norime pasidaryti kažkokį GUI per naršyklę, kažką greitai prototipuoti, Flask yra labai geras pasirinkimas. Su flask yra pakankamai paprasta gaminti API's. Diegiasi pip install flask. Ši paskaita bus greita įžanga, kitose nagrinėsime išsamiau.

## Kaip sukurti minimalią svetainę:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "<h1>Čia mano naujas puslapis</h1>"

if __name__ == "__main__":
    app.run(debug=True)
```

## Kaip puslapyje atvaizduoti įvestą kintamąjį:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/<name>")
def user(name):
    return f"Labas, {name}"

if __name__ == "__main__":
    app.run()
```

## Kaip sukurti ir panaudoti HTML šabloną:

**Main** faile:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/<name>")
def user(name):
    return f"Labas, {name}"

if __name__ == "__main__":
    app.run()
```