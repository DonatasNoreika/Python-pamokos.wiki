## Kaip padaryti, kad svetainėje būtų atvaizduojamos info žinutės

Iš pradžių padarome, kad žinutės būtų atvaizduojamos pagrindiniame html (base.html). Vietoje, kur atvaizduojamas puslapio turinys (page content), prieš pat bloką "block content" įrašome šį kodą:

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