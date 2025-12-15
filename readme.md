# Entrega Final - Automation Testing - Alan Brance

## Propósito
Este proyecto tiene como objetivo automatizar pruebas sobre el flujo básico de navegación en un e-commerce utilizando el sitio [Swag Labs](https://www.saucedemo.com/). El flujo contempla el inicio de sesión, la adición de productos al carrito y la validación de elementos clave de la interfaz, como menús y otros componentes esenciales.

## Tecnologías utilizadas
Para ello, se vale de las siguiente tecnologías, a saber:
- Python 3.13.3
- Pytest
- Selenium WebDriver
- Git y Github.
- Google Chrome 141.0.7390.77
- Windows 10 

## Instalación de dependencias
Las dependencias utilizadas en este proyecto pueden verse en *requirements.txt*.
Para instalar las depencias necesarias debemos ejecutar el siguiente comando:
```
pip install -r requirements.txt
```

## Ejecución de pruebas
Para la ejecución de pruebas, debemos ejecutar el siguiente comando en la consola:
```
pytest tests/ -v --html=reports/reporte.html
```