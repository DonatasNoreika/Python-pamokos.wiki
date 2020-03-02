## Main faile:

```python
from flask import Flask, request, render_template, session, redirect
import pandas as pd
from sqlalchemy import create_engine

engine = create_engine('sqlite:///darbuotojai.db')
df = pd.read_sql_table("DARBUOTOJAI", engine)
app = Flask(__name__)

@app.route('/')
def html_table():
    return render_template('dataframe.html', tables=[df.to_html(classes='data')], titles=df.columns.values)

if __name__ == '__main__':
    app.run()
```