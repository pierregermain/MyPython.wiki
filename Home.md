Welcome to the MyPython wiki!

Resumen del libro *Black Hat Python*

# Instalación

## Python
`python --version` - debe darnos la 2.7

```
apt-get install python-setuptools python-pip
pip install github3.py

python
>>> import github3
>>> exit()
```

## WingIDE

```
dpkg -i wingide5_5.0.9-1_i386.deb
apt-get -f install
```

#### Otros IDE's
 - https://github.com/spyder-ide/spyder
 - [Aptana](http://advanced-python.readthedocs.org/en/latest/setup/aptana.html)
    - Para hacerlo funcionar en OSX hay que añadir las *fuentes de Lib* a *lib*

### Ejemplo

```
def sum(number_one,number_two):
 number_one_int = convert_integer(number_one)
 number_two_int = convert_integer(number_two)

 result = number_one_int + number_two_int

 return result
def convert_integer(number_string):

 converted_integer = int(number_string)
 return converted_integer
answer = sum("1","2")
```