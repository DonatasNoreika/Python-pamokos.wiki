# Pavyzdys Nr. 1
### Kaip nuskaityti norimą svetainės bloką (pirmą):

```python
from bs4 import BeautifulSoup
import requests

source = requests.get('https://www.delfi.lt/').text
soup = BeautifulSoup(source, 'html.parser')
blokas = soup.find('div', class_ = 'headline')
print(blokas.prettify())
```
### Kaip išrinkti norimą informaciją iš bloko:

```python
from bs4 import BeautifulSoup
import requests

source = requests.get('https://www.delfi.lt/').text
soup = BeautifulSoup(source, 'html.parser')
blokas = soup.find('div', class_ = 'headline')

kategorija = blokas.find('div', class_ = 'headline-category').text.strip()

tekstas = blokas.find('a', class_ = 'CBarticleTitle').text.strip()
print(kategorija)
print(tekstas)
```

### Kaip gauti visų blokų informaciją:

```python
from bs4 import BeautifulSoup
import requests

source = requests.get('https://www.delfi.lt/').text
soup = BeautifulSoup(source, 'html.parser')
blokai = soup.find_all('div', class_ = 'headline')

for blokas in blokai:
    try:
        kategorija = blokas.find('div', class_ = 'headline-category').text.strip()
        tekstas = blokas.find('a', class_ = 'CBarticleTitle').text.strip()
        print(kategorija)
        print(tekstas)
    except:
        pass
```

### Kaip įrašyti gautą informaciją į csv failą:

```python
from bs4 import BeautifulSoup
import requests
import csv

source = requests.get('https://www.delfi.lt/').text
soup = BeautifulSoup(source, 'html.parser')
blokai = soup.find_all('div', class_ = 'headline')

with open("delfi naujienos.csv", "w", encoding="UTF-8", newline='') as failas:

    csv_writer = csv.writer(failas)

    csv_writer.writerow(['Kategorija', 'Tekstas'])
    for blokas in blokai:
        try:
            kategorija = blokas.find('div', class_ = 'headline-category').text.strip()
            tekstas = blokas.find('a', class_ = 'CBarticleTitle').text.strip()
            csv_writer.writerow([kategorija, tekstas])
        except:
            pass
```