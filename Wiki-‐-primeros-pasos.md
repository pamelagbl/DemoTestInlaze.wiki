# Primeros pasos Inlaze

<aside>
💡 Consejo de Notion: al crear una página, es importante darle un título claro y aportar algo de contenido. Esto podría incluir verificar la información, resumir el tema o compartir tus pensamientos y opiniones sobre algo que te importe.

</aside>

# Introducción

Este proyecto contiene una serie de pruebas automatizadas para validar la funcionalidad de un sistema de registro de usuarios, incluyendo la validación de contraseñas y nombres completos.

El proyecto utiliza Selenium para la automatización del navegador y unittest para la estructuración y ejecución de las pruebas.

## Instalación y Configuración

## Requisitos Previos

- Python 3.x
- Selenium
- WebDriver para el navegador que estés utilizando (ChromeDriver, GeckoDriver, etc.)
- Un navegador web compatible (por ejemplo, Google Chrome)

## Pasos de Instalación

1. Clona este repositorio en tu máquina local:
    
    ```bash
    git clone <https://github.com/tu-usuario/nombre-del-repositorio.git>
    
    ```
    
2. Navega por la ruta

```bash
cd nombre-del-repositorio
```

1. Crea un entorno virtual (opcional pero recomendado):

```bash
python -m venv venv
source venv/bin/activate  
# En Windows usa 
venv\Scripts\activate
# En Mac/Linux
source venv/bin/activate

```

1. **Instalar las dependencias necesarias**:
Asegúrate de tener selenium  instalados

```
pip install selenium
pip install selenium webdriver_manager

```

## Configuración Ejecución de Pruebas

### Configuración entorno de Pruebas

Asegúrate de tener el WebDriver para el navegador que planeas usar. Por ejemplo, para Chrome:

### Configurar la Ejecución en IntelliJ IDEA

Abrir la Configuración de Ejecución:

1. Ve a Run en la barra de menú superior y selecciona ‘Edit Configurations...’
Agregar una Nueva Configuración:
2. Si no tienes ninguna configuración de ejecución creada para tus pruebas, haz clic en el botón + en la esquina superior izquierda de la ventana Run/Debug Configurations.
Selecciona Python para agregar una nueva configuración de Python.
Configurar la Configuración de Ejecución:
3. Name: Asigna un nombre a tu configuración. Por ejemplo, Run Selenium Tests.
Script path: Especifica la ruta al archivo que deseas ejecutar (por ejemplo, tu archivo de prueba test_login.py). Puedes usar el botón ... para navegar hasta el archivo.
Python interpreter: Asegúrate de que esté seleccionado el entorno virtual que creaste. Debe estar listado como uno de los Python Interpreters. Si no ves tu entorno virtual, haz clic en el icono del engranaje y selecciona ‘Add...’ para agregar el intérprete del entorno virtual.
Opciones Adicionales:
4. Working directory: Asegúrate de que el directorio de trabajo esté configurado correctamente. Usualmente, esto debe ser el directorio raíz de tu proyecto.
Parameters: Si necesitas pasar parámetros al script, puedes hacerlo en este campo.
Aplicar y Guardar:
5. Haz clic en Apply para guardar la configuración y luego en OK para cerrar la ventana.
Ejecutar la Configuración:
6. Ahora, puedes seleccionar tu configuración desde el menú desplegable en la parte superior derecha de la ventana de IntelliJ IDEA.
7. Haz clic en el botón de ejecución (Run) para correr tu script de pruebas.

### Ejemplo de Configuración de Ejecución

Imagina que tu archivo de prueba se llama `test_login.py` y está en el directorio `tests`. La configuración debería ser algo como esto:

- **Name**: `Run Selenium Tests`
- **Script path**: `/ruta/a/tu/proyecto/tests/test_login.py`
- **Python interpreter**: Selecciona el entorno virtual `venv`
- **Working directory**: `/ruta/a/tu/proyecto`

Nota: Esta configuración asegura que el script de prueba se ejecute usando el entorno virtual correcto y con la configuración adecuada. 

### Ejecución de las Pruebas

Para ejecutar todas las pruebas, usa el siguiente comando:

```bash
python -m unittest discover -s tests
```

## Primeros Pasos

### Uso del Modelo Page Object Model (POM)

El Page Object Model (POM) es un patrón de diseño utilizado en pruebas automatizadas que promueve la creación de una clase por cada página web o componente significativo en la aplicación bajo prueba. Cada clase contiene los métodos que interactúan con los elementos de esa página, permitiendo una separación clara entre la lógica de las pruebas y la lógica de la interfaz de usuario. Esto hace que las pruebas sean más mantenibles y escalables.

### Ventajas del POM

- **Mantenibilidad**: Los cambios en la interfaz de usuario de la aplicación se reflejan en un solo lugar.
- **Reutilización**: Los métodos de una página pueden ser reutilizados en múltiples pruebas.
- **Claridad**: La separación entre la lógica de las pruebas y la lógica de la interfaz de usuario mejora la legibilidad del código.

### Estructura del Proyecto

nombre-del-repositorio/
├── [[README.md](http://readme.md/)](http://readme.md/)
├── requirements.txt
├── tests/
│   ├── test_user_registration.py
│   ├── test_login.py
│   └── ...
├── pages/
│   ├── base_page.py
│   ├── register_user_page.py
│   └── login_page.py
└── ...

Nota: 

- `tests/`: Contiene los archivos de prueba.
- `pages/`: Contiene las clases de página para la estructura Page Object Model (POM).

### Clases del Modelo POM

### BasePage

`BasePage` es una clase base que contiene métodos comunes a todas las páginas, como la inicialización del driver y métodos de utilidad para interactuar con elementos web.

## Bloques de código

Ejemplo de código en Python

BasePage

```python
page_objects/login_page.py
from selenium.webdriver.common.by import By

class LoginPage:
    def __init__(self, driver):
        self.driver = driver
        self.username_field = (By.ID, 'username')
        self.password_field = (By.ID, 'password')
        self.login_button = (By.ID, 'loginButton')

    def enter_username(self, username):
        self.driver.find_element(*self.username_field).send_keys(username)

    def enter_password(self, password):
        self.driver.find_element(*self.password_field).send_keys(password)

    def click_login(self):
        self.driver.find_element(*self.login_button).click()
```

- Este archivo define la clase `LoginPage` que hereda de `BasePage` y contiene métodos específicos para interactuar con la página de inicio de sesión. La clase se utiliza para encapsular la lógica de interacción con los elementos de la página de login.

LoginTest

```python

tests/login_test.py
import unittest
from selenium import webdriver
from pages.login_page import LoginPage  # Asegúrate de que la ruta sea correcta
class TestLogin(unittest.TestCase):
	def setUp(self):
		self.driver = webdriver.Chrome()
		self.driver.get("https://test-qa.inlaze.com/auth/sign-in")
		self.login_page = LoginPage(self.driver)
		
	def test_successful_login(self):
    self.login_page.enter_username("valid_username")
    self.login_page.enter_password("ValidPass123!")
    self.login_page.click_login()

    # Verificar que el login fue exitoso (esto depende de la lógica de tu aplicación)
    # Aquí puedes agregar una aserción que verifique la URL o algún elemento visible solo después de un login exitoso
    self.assertIn("dashboard", self.driver.current_url, "Login failed when it should have succeeded.")

def tearDown(self):
    self.driver.quit()
    
if **name** == "**main**":
unittest.main()
```

### Importaciones

- `selenium.webdriver.common.by.By`: Se usa para localizar elementos en la página web.
- `.base_page import BasePage`: Importa la clase `BasePage` desde el archivo `base_page.py`. `BasePage` es la clase base que contiene métodos comunes a todas las páginas.
- `import re`: Importa el módulo de expresiones regulares de Python para validar el formato de la contraseña.

```python
from [selenium.webdriver.common.by](http://selenium.webdriver.common.by/) import By
from .base_page import BasePage
import re
```

## Definición de la Clase LoginPage

- `__init__`: Método constructor que inicializa la instancia de la clase `LoginPage`
- `self.username_field`: Localizador del campo de nombre de usuario.
- `self.password_field`: Localizador del campo de contraseña.
- `self.login_button`: Localizador del botón de inicio de sesión.

```python
class LoginPage(BasePage):
def **init**(self, driver):
super().**init**(driver)
self.username_field = ([By.ID](http://by.id/), "username")
self.password_field = ([By.ID](http://by.id/), "password")
self.login_button = ([By.ID](http://by.id/), "login")
```

Métodos de la Clase LoginPage

Método `enter_username` y  `enter_password`

Este método encuentra el campo de nombre de usuario y password utilizando su localizador y luego ingresa el nombre de usuario y password proporcionado como parámetro.

```python
def enter_username(self, username):
    self.driver.find_element(*self.username_field).send_keys(username)
    
def enter_password(self, password):
    self.driver.find_element(*self.password_field).send_keys(password)
```

Método `click_login`

Este método encuentra el botón de inicio de sesión utilizando su localizador y realiza un clic en él para intentar iniciar sesión.

```python
def click_login(self):
    self.driver.find_element(*self.login_button).click()
```

**Nota:** En Python, el operador `*` se utiliza para desempaquetar argumentos cuando se llama a una función. En el contexto de Selenium, `self.email_field` es una tupla que contiene el método de localización y el valor del localizador, por ejemplo, `(By.ID, "email")`.

Es decir, `*self.email_field` desempaqueta la tupla `(By.ID, "email")` en dos argumentos separados, como si se escribiera:

```python
self.driver.find_element(By.ID, "email").get_attribute('value')
```

Método `validate_password_format`

Este método valida que la contraseña cumpla con las siguientes reglas:

- Contenga al menos una letra mayúscula.
- Contenga al menos una letra minúscula.
- Contenga al menos un dígito.
- Contenga al menos un carácter especial.
- Tenga una longitud mínima de 8 caracteres.

Si la contraseña cumple con todas estas reglas, el método devuelve `True` y un mensaje indicando que la contraseña es válida. De lo contrario, devuelve `False` y un mensaje indicando las reglas que la contraseña debe cumplir

```python
def validate_password_format(self, password):
    if (re.search(r'[A-Z]', password) and
        re.search(r'[a-z]', password) and
        re.search(r'[0-9]', password) and
        re.search(r'[\\W_]', password) and
        len(password) >= 8):
        return True, "Password is valid."
    else:
        return False, "Password must contain at least one uppercase letter, one lowercase letter, one digit, and one special character."

```

BaseTest

Este archivo define una clase de tests que usa `unittest` para probar las funcionalidades de la página de login.

Importaciones

- `import unittest`: Importa el módulo `unittest` para crear las pruebas.
- `from selenium import webdriver`: Importa el controlador web de Selenium para interactuar con el navegador.
- `from pages.login_page import LoginPage`: Importa la clase `LoginPage` desde el archivo `login_page.py`.
- `class TestLogin(unittest.TestCase)`: Define una clase de tests que hereda de `unittest.TestCase`

```python
import unittest
from selenium import webdriver
from pages.login_page import LoginPage  # Asegúrate de que la ruta sea correcta
class TestLogin(unittest.TestCase):
def setUp(self):
self.driver = webdriver.Chrome()
self.driver.get("https://test-qa.inlaze.com/auth/sign-in")
self.login_page = LoginPage(self.driver)
```

Método `setUp` 
Este método se ejecuta antes de cada test. Inicializa el navegador y abre la URL de la página de inicio de sesión. También crea una instancia de `LoginPage`.

```python
def setUp(self):
    self.driver = webdriver.Chrome()
    self.driver.get("<https://test-qa.inlaze.com/auth/sign-in>")
    self.login_page = LoginPage(self.driver)
```

Test para Login Exitoso

- `def test_successful_login(self)`: Define un método de test para un login exitoso.
- Ingresa un nombre de usuario y contraseña válidos y hace clic en el botón de login.
- Verifica que el login fue exitoso comprobando que la URL contiene "dashboard"

```python
def test_successful_login(self):
    self.login_page.enter_username("valid_username")
    self.login_page.enter_password("ValidPass123!")
    self.login_page.click_login()

    # Verificar que el login fue exitoso (esto depende de la lógica de tu aplicación)
    # Aquí puedes agregar una aserción que verifique la URL o algún elemento visible solo después de un login exitoso
    self.assertIn("dashboard", self.driver.current_url, "Login failed when it should have succeeded.")
```

Método `tearDown`

Este método se ejecuta después de cada test y cierra el navegador.

```python
def tearDown(self):
    self.driver.quit()
```

Ejecutar los Tests

```python
if **name** == "**main**":
unittest.main()
```

Nota: Este desglosamiento proporciona una visión clara de cómo se estructura un archivo de test para la funcionalidad de login utilizando el patrón Page Object Model (POM) y el módulo `unittest`.