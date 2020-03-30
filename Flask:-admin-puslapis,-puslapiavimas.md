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

# Įrašų puslapiavimas svetainėje

## Pakoreguojame įrašų atvaizdavima Flask punkcijoje:
```python
@app.route("/irasai")
@login_required
def records():
    db.create_all()
    page = request.args.get('page', 1, type=int)
    visi_irasai = Irasas.query.filter_by(vartotojas_id=current_user.id).order_by(Irasas.data.desc()).paginate(page=page, per_page=5)
    return render_template("irasai.html", visi_irasai=visi_irasai, datetime=datetime)
```
Paaiškinimai:
* page = pasiima http iš užklausos page objektą, defaultu nustato 1 ir nurodo integer tipą (type=int)
* visi įrašai užklausoje kviečiame .paginate() funkciją ir jai paduodame prieš tai gautą page objektą bei kiek įrašų norėsime matyti viename puslapyje.
* Įrašai taip pat rūšiuojami pagal datą atbulai, kad naujausi būtų matomi pirmajame puslapyje.
* Taip pat filtruojami, kad būtų rodomi tik priklausantys prisijungusiam vartotojui.

## Pakeičiame susijusį html puslapį:
```jinja
{% extends "base.html" %}

{% block content %}

{% if visi_irasai %}
{% for irasas in visi_irasai.items %}
<hr>
{% if irasas.pajamos %}
<p>Pajamos: {{irasas.suma}}</p>
<p>Data: {{ datetime.strftime(irasas.data, "%Y-%m-%d %H:%M:%S")}}</p>
{% else %}
<p>Išlaidos: {{irasas.suma}}</p>
<p>Data: {{irasas.data}}</p>
{% endif %}
<a href="{{ url_for('delete', id=irasas['id']) }}">Ištrinti</a>
<a href="{{ url_for('update', id=irasas['id']) }}">Redaguoti</a>
{% endfor %}
<hr>
{% for page_num in visi_irasai.iter_pages(left_edge=1, right_edge=1, left_current=1, right_current=2) %}
  {% if page_num %}
    {% if visi_irasai.page == page_num %}
      <a class="btn btn-info mb-4" href="{{ url_for('records', page=page_num) }}">{{ page_num }}</a>
    {% else %}
      <a class="btn btn-outline-info mb-4" href="{{ url_for('records', page=page_num) }}">{{ page_num }}</a>
    {% endif %}
  {% else %}
    ...
  {% endif %}
{% endfor %}
{% endif %}

<p><a href="{{ url_for('new_record')}}">Naujas įrašas</a></p>

{% endblock %}
```
Paaiškinimai:
* Pirmame for cikle pakeičiame visi_irasai į visi_irasai.items. Taip išvengsime iteravimo klaidos.
* Po visų įrašų for ciklo, įdedame papildomą for ciklą per įrašus. Iškviečiame funkciją .iter_pages() ir jai nurodome, kiek puslapių mygtukų norėsime kairėje, dešinėje, prieš ir už aktyvaus puslapio.
* Pirmas {% if page_num %} prafiltruoja tik aktyvius puslapius, nes sąraše visi_irasai.iter_pages() lieka ir None objektų.
* Antras {% if visi_irasai.page == page_num %} atfiltruoja aktyvaus puslapio rodinį: jam pritaikytas kitoks stilius (spalva), nei neaktyviems puslapiams, kurių rodinys atvaizduojamas {% else %} skiltyje.