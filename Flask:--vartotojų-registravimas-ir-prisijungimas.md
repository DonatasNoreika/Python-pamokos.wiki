# Kaip padaryti, kad svetainėje būtų atvaizduojamos info žinutės

Iš pradžių padarome, kad žinutės būtų atvaizduojamos pagrindiniame html (base.html). Vietoje, kur atvaizduojamas puslapio turinys (page content), prieš pat bloką "block content", įrašome šį kodą:

```jinja
<!-- Page Content -->
<div class="container">
    <br>
    {% with messages = get_flashed_messages(with_categories=true) %}
        {% if messages %}
            {% for category, message in messages %}
                <div class="alert alert-{{ category }}">
                    {{ message }}
                </div>
            {% endfor %}
        {% endif %}
    {% endwith %}
    {% block content %}
    {% endblock %}
</div>

```
Šiame kode gaunamos visos žinutės (messages) kartu su kategorijomis (success, danger, error ir pan) ir atvaizduojamas jų tekstas, pagal kategoriją atitinkamai pritaikant bootstrap stilių (atitinkamą spalvą).

Tuomet galime aktyvuoti pranešimo žinutes kode, pavyzdžiui:
```python
flash('Sėkmingai prisiregistravote! Galite prisijungti', 'success')
```
Tam kviečiama flash funkcija ir į argumentus paduodamas žinutės tekstas (pirmas argumentas) ir kategorija.