# Log de desarrollo

# Viernes, 21-Junio-2024

Voy a comenzar las utilidades icerv, que son las excusa para documentar, aprender y afianzar conocimientos diversos. Voy a intentar hacer todo desde el vscode, definiendo las tareas necesarias. Quiero evitar, en la medida de lo posible, utilizar la línea de comandos. Creo que esto es la clave para enseñar a las personas recién llegadas a la tecnología

Empiezo creando el repo desde cero, y creando el fichero **get-rars.py**:

```python
print("Hola...")
print("Vaamos!")
```

Este es el estado en el vs-code (**1.90.2**)

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-01.png)  

Estas son las extensiones que tengo instaladas para trabajar con python: **Python**, **Python Debugger**, **Python Environment Manager**, **Pylance**, **isort**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-02-extensions.png)  

Pinchando en el icono de python de la izquierda se pueden ver los diferentes entornos y versiones de python que están instaladas

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-03-python.png)  

Con estas extensiones instaladas, y sin hacer nada adicional se puede ejecutar el programa `get-rars.py`. Nos vamos a la parte de **depuración** y pinchamos en **Run and Debug**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-04-debug.png)  

Pinchamos ahora en la opción **Python File**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-05-debug.png)  

Se abre un terminal en la parte de la izquierda y se ejecuta el archivo de python llamando al intérprete de python que teníamos seleccionados (python 3.10 en este caso)

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-06-debug.png)  

Si queremos simplemente ejecutar el archivo python rápidamente, siempre podemos pinchar en el botón de play que hay en la parte superior derecha de la ventana de edición

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-07-run.png)  

Al pinchar, se abre el terminal y se **ejecuta** el archivo con el python actual:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-07-run.png)  

También podemos depurar de una manera rápida. Primero ponemos un breakpoint (1), luego pinchamos en la flecha situada a la derecha del botón de play anterior (2) y seleccionamos la opción **Debug python file**:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-09-debug.png)  

Al hacerlo se abre el terminal y se ejecuta el programa de python en modo **depuración**. Vemos cómo se pasa automáticamente al modo depuración. Nos aparecen los controles de depuración en la parte superior y el programa se para en el primer breakpoint

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-10-debug.png)  

Ahora apretamos en la opción de **step over** (Tecla F10) para ejecutar la instrucción actual. En el terminal vemos que aparece el mensaje "Hola". También vemos cómo ahora se para en la siguiente instrucción, que queda a la espera para ejecutarse

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-11-debug.png)

Si ahora volvemos a apretar F10, se ejecuta la siguiente instrucción (que es la última). Aparece el siguiente mensaje: "vaamos!" y, como es la última instrucción, se sale del modo depuración

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-21-vscode-12-debug.png)  

Nos fijamos que ahora el símbolo del play ha cambiado: tiene el icono de play y un bicho (bug). Esto nos permite volver a depurar simplemente con pincharlo de nuevo. La última operación seleccionada es la que queda visible

# Sábado, 22-Junio-2024

## Cambiando el entorno de python

Los ejemplos anteriores se han ejecutado con el entorno de python 3.10.2, que es el que estaba por defecto. Pero esto lo podemos cambiar. Podemos seleccionar cualquier de los que tengamos instalados en el sistema. Pinchamos en el icono de python de la parte izquierda, y nos aparecerá en el lateral izquierdo todos los entornos python disponibles

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-01-python-env.png)  

En la parte superior aparece el entorno actual (y también lo vemos en la esquina inferior derecha). Vamos a Ejecutar el script de pruebas pero usando python 3.8, por ejemplo. Para ello seleccionamos python 3.8.18 y pinchamos en el icono de la estrella

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-02-python-env.png) 

Al hacerlo nos cambia el entorno por defecto, y lo vemos reflejado en el laterior izquierdo (parte superior) y también en la esquina inferior derecha

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-03-python-env.png)

Si ahora ejecutamos el script como ya sabemos hacer, el entorno que se usa es 3.8.18 y NO el anterior 3.10.2

## Usando entornos virtuales

Lo interesante de todo esto es que podemos crear los entornos virtuales fácilmente, sin usar la línea de comandos. Para ello pinchamos en el icono de python (como antes), y le damos al icono '+' que está en la izquierda de **Venv**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-04-python-venv.png)  

Se nos abre un desplegable en el que está señalado el entorno de python actual. Seleccionamos la versión de python que queremos incluir en nuestro entorno virtual. Por ejemplo la última: python 3.10.12

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-05-python-venv.png)  

Nos aparece una notificación en la parte interior indicando que se está creando el entorno virtual de python. Nos aparecerá otra en paralelo que nos dice si queremos seleccionar este entorno para trabjar con él

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-06-python-venv.png)  

De momento pinchamos en **NO**, para hacerlo manualmente

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-07-python-venv.png) 

Vemos que nos aparece ahora el nuevo entorno virtual dentro de la carpeta **Venv**:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-08-python-venv.png) 

Y se comporta como otro entorno más. Así que lo podemos seleccionar pinchando en la estrella

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-09-python-venv.png)  

Ese entorno virtual es nuestro python por defecto! Si miramos los archivos vemos que se ha creado la carpeta **.venv**, que es la que contiene nuestro entorno virtual

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-10-python-venv.png)  

Ahora ejecutammos el script `get-rars.py`:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-11-python-venv.png)  

Vemos que en el terminal efectivamente estamos dentro del entorno virtual **.venv**

Lo interesante es que podemos ver qué paquetes hay instalados en el entorno virtual. Por defecto no hay ninguno, salvo pip y setuptools

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-12-python-venv.png)  

## Instalando paquetes

La instalación de paquetes es **muy fácil**!!! Seleccionamos el entorno donde queremos instalar los paquetes y pinchamos en la lupa:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-13-python-install.png)  

Escribirmos el nombre del paquete a instalar, o bien cualquier otro nombre para hacer una búsqueda. Vamos a probar a instalar el paquete **colorama**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-14-python-install.png)  

Pinchamos en **colorama** y se nos instala automáticamente. Ahora lo podemos ver dentro del entorno:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-15-python-install.png)  

Vamos a comprobar que funciona. Modificamos el código para imprimir mensajes en color, siguiendo la API de colorama:

```python
from colorama import Fore, Style

print("Hola...")
print("Vaamos!")
print(Fore.RED + "Texto en Rojo!!")
print(Fore.GREEN + "Texto en verde")
print(Style.RESET_ALL)
print("Normal")
```
  
![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-17-colorama.png)  

> [!NOTE] 
> Podría ocurrir que no detecte el módulo `colorama` y que el editor lo muestre subrayado con error. En ese caso cerrar el proyecto y volver a abrirlo para que se refresque todo

Ahora ya lo podemos ejecutar con normalidad, y veremos los textos en color:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-18-colorama.png)  

## Eliminar paquetes

Los paquetes se desinstalan muy fácilmente. Sólo hay que seleccionar el paquete en cuestión y pinchar en el icono de la basura

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-19-uninstall.png)  

## Mostrar las dependencias

Al seleccionar un paquete tenemos la opción de volcar a un fichero todas las dependencias:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-20-req.png)  

Se nos crea el fichero `requirements.txt` con TODAS las dependencias. Aunque en este ejemplo sólo hay una única dependencia (colorama)

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-21-req.png)  

## Lint

Para el analisis de los programas en python hay dos utilidades muy extendidas: **flake8** y **pylint**. Vamos a configurar primero pylint. Lo instalamos como ya sabemos. Nos aparecerá como dependencia del paquete, aunque también aparecerán todos el resto de paquetes de los que depende pylint

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-22-pylint.png)  

Primero vamos a utilizar **pylint** desde el terminal. Abrimos el terminal (o usamos el que ya había abierto de la ejecución) y ejecutamos el comando: `pylint get-rars.py`

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-22-vscode-23-pylint.png)  

Vemos cómo nos aparecen varios errores. Y delante del comando ejecutado aparece una cruz roja indicando que se ha ejecutado con errores. Esto es lo bueno del **lint**. Aunque es un programa extremadamente sencillo, hay cosas que se pueden mejorar

Antes de arreglar el código vamos a automatizar esta tarea de **Lint**. No queremos escribirla en el terminal (aunque por supuesto podríamos hacerlo)

# Domingo, 23-Junio-2024

## Automatizar Lint

Vamos a configurar una tarea para que se ejecute el comando `pylint get-rars.py`. Pinchamos en **Terminar/Run Task**. Se nos abre un desplegable. Seleccionamos la opción `Configure a task`

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-01-lint.png)  

En el siguiente desplegable seleccionamos `Create tasks.json from template`

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-02-lint.png)  

Y luego `Others`

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-03-lint.png)  

Se nos crea el fichero `tasks.json`, dentro de la carpeta `.vscode`, con una tarea "hola mundo". Esta tarea se llama `echo` y simplemente ejecuta el comando `echo Hello` en un terminal. 

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-04-lint.png)  

Este es el fichero:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "echo",
            "type": "shell",
            "command": "echo Hello"
        }
    ]
}
```
Para comprobar su funcionamiento lo vamos a ejecutar. Pinchamos en ```Terminal/Run task```, y en el desplegable que aparece veremos la nueva tarea creada: **echo**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-05-lint.png)  

La ejecutamos. En el nuevo desplegable pinchamos en la primera opción: `continue without scanning the task output` 

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-06-lint.png)  

Se nos abre el terminal y se ejecuta el comando. Ahí podemos ver el mensaje `Hello`

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-07-lint.png)  

Editamos el fichero `task.json` para modifar la tarea `echo` por `Lint`, y que se ejecute el comando `pylint get-rars.py` (o también el comando equivalente `python -m pylint get-rars.py`

Esta es el nuevo `tasks.json`:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Lint",
            "detail": "pylint",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": ["-m", "pylint", "get-rars.py"],
        }
    ]
}
``` 

El **comando** que se ejecuta se le pasa a través de una variable del sistema de vscode:  `${command:python.interpreterPath}` que tiene el path del intérprete de python que tenemos seleccionado. Los **argumentos** se pasan como un array de cadenas. Cada elemento es uno de los parámetros que pasamos, que en la linea de comandos van separados por espacios. En este caso estamos ejecutando `python -m pylint get-rars.py`

Para ejecutarlo lo hacemos igual que con la tarea `echo`. Pinchamos en `Terminar/Run Task`. Ahí nos aparece la nueva tarea: **Lint**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-08-lint.png)  

Al pinchar nos vuelve a aparecer un desplegable, donde indicamos la opción `continue without scanning the task output`. Pinchamos en ella...y se nos ejecuta el lint

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-09-lint.png)  

## Configurando el Lint

Ya tenemos el comando `pylint get-rars.py` automatizado, pero ahora vamos a integrarlo mejor con el vscode. Configuramos la tarea de lint para que se parsee el mensaje de salida y obtener la línea donde se produce el error, para que se nos indique directamente en el código. Este es el nuevo `tasks.json`:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Lint",
            "detail": "pylint",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": ["-m", "pylint", "get-rars.py"],
            "problemMatcher": {
		        "owner": "python",
		        "fileLocation": [
			        "relative",
			        "${workspaceFolder}"
		        ],
		        "pattern": {
			        "regexp": "^(.*):(\\d+):(\\d+):\\s+(W|E|C).+:\\s+(.*)$",
			        "file": 1,
			        "line": 2,
			        "column": 3,
			        "severity": 4,
			        "message": 5
		        }
	        }
        }
    ]
}
```

Se ha añadido la propiedad **problemMatcher** que es la que parsea y extrae la información para que el vscode muestre la línea del error, así como el propio error

Ahora, además, como hemos configurado esa propiedad, al ejecutar la tarea `Lint` ya no nos preguntará nada más... directamente la ejecutará, parseará el resultado y nos lo mostrará gráficamente

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-10-lint.png)  

Por último cambiamos la presentación. Queremos que se limpie el terminal antes de ejecutar el comando, y que NO salga el mensaje final. Todo esto lo configuramos en la propiedad **presentation**

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Lint",
            "detail": "pylint",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": ["-m", "pylint", "get-rars.py"],
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared",
                "showReuseMessage": false,
                "clear": true, 
            },
            "problemMatcher": {
		        "owner": "python",
		        "fileLocation": [
			        "relative",
			        "${workspaceFolder}"
		        ],
		        "pattern": {
			        "regexp": "^(.*):(\\d+):(\\d+):\\s+(W|E|C).+:\\s+(.*)$",
			        "file": 1,
			        "line": 2,
			        "column": 3,
			        "severity": 4,
			        "message": 5
		        }
	        }
        }
    ]
}
```

Con esto ¡ya lo tenemos listo!

## Eliminado los errores del Lint

Ahora que ya lo tenemos integrado, vamos a solucionar los problemas del lint. El Lint nos dice que hay que añadir documentación al inicio, así como modificar el nombre del fichero. Lo solucionamos y volvemos a lanzar el lint:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-11-lint.png)  

Ahora ya no aparece ningún error!!

## Configurando Lint para cualquier fichero

La tarea de lint que tenemos hasta ahora sólo actúa en el fichero `get_rars.py`. Para que actúe en el fichero que tenemos abierto en el editor modificamos el fichero `task.json` para utilizar la variable del sistema `${file}`. Así es como queda el `task.json` definitivo:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Lint",
            "detail": "pylint",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": ["-m", "pylint", "${file}"],
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared",
                "showReuseMessage": false,
                "clear": true, 
            },
            "problemMatcher": {
		        "owner": "python",
		        "fileLocation": [
			        "relative",
			        "${workspaceFolder}"
		        ],
		        "pattern": {
			        "regexp": "^(.*):(\\d+):(\\d+):\\s+(W|E|C).+:\\s+(.*)$",
			        "file": 1,
			        "line": 2,
			        "column": 3,
			        "severity": 4,
			        "message": 5
		        }
	        }
        }
    ]
}
```

## Formateando el codigo (Black)  

Una utilidad muy interesante en python es el paquete **black**, que formatea automáticamente el código para cumplir con los códigos de estilo. Para utilizarlo instalamos el paquete `black` como ya sabemos, y ejecutamos en la consola `python -m black get_rars.py`

En el archivo `task.json` añadimos una nueva configuración:

```json
{
            "label": "Format",
            "detail": "black",
            "type": "shell",
            "command": "${command:python.interpreterPath}",
            "args": ["-m", "black", "${file}"],
            "presentation": {
                "echo": true,
                "reveal": "always",
                "focus": false,
                "panel": "shared",
                "showReuseMessage": false,
                "clear": true, 
            },
            "problemMatcher": []
        }
```

Ahora al ejecutar la opción **Terminal/Run Tasks** nos aparecen las dos tareas configuradas

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-12-black.png)  

Ejecutamos el formateador:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-task-13-black.png)  

Nos indica que no se ha modificado nada porque el código ya está bien formateado

## Depurar con launch.json

Ya sabemos depurar los programas, de manera fácil. Pero vamos a configurarlo manualmente porque tenemos más opciones para, y también porque nos servirá para depurar otros programas que no están en python

Pinchamos en la parte de depuración y luego en **create a launch.json file**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-launch-14-debug.png)  

En el desplegable que aparece pinchamos en **Python Debugger**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-launch-15-debug.png)  

Y ahora en **Python File**

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-launch-16-debug.png)  

Se nos crea el fichero `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python Debugger: Current File",
            "type": "debugpy",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal"
        }
    ]
}
```

Ahora ya podemos depurar. Ponemos un Breakpoint y ejecutamos la tarea: "Python Debugger: Current File"

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-launch-18-debug.png)  

Y la depuración comienza!!!

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-launch-19-debug.png)  

Lo interesante es que ahora sólo hay que abrir el fichero python a depurar, poner un breakpoint y darle al F5. La depuración comienza muy rápido! También, al tenerlo en el launch.json, se pueden costumizar muchas opciones

## Test unitarios

Para los tests unitarios en python existen dos frames principales: unittest y pytest. El primero es el estándar de python, y está integrado su biblioteca estándar. El segundo se instala a parte. Este segundo es el usado en apio/icm... 

Yo de momento voy a usar `unittest`. Primero tengo que aprender a utilizarlo... voy a empezar a leer aquí:

https://docs.python.org/3/library/unittest.html

Comienzo primero con un test hola mundo para entender bien cómo funciona el modulo unittest. Este es el código: (test.py)

```python
"""Simple test for the get_rars script"""

import unittest


class Test1(unittest.TestCase):
    """Initial tests"""

    # --- All the test methods defined should start with
    # --- the name "test"

    def test_msg1(self):
        """Testing..."""

        a = True
        self.assertTrue(a)


if __name__ == "__main__":
    unittest.main()

```

Lo bueno es que lo podemos ejecutar directamente. Este es el resultado:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-vscode-20-test.png)  

Se ejecutan los test y como se pasan, el resultado muestra OK. Lo interesante de esto es que podemos poner un Breakpoint y seguir el flujo de los tests!!

Para que sea más verboso, hay que ejecutar el test con el flag -v. Lo he añadido en el fichero `launch.json` como la configuración `Test`:

```json
{
    "name": "Test",
    "type": "debugpy",
    "request": "launch",
    "program": "${file}",
    "args": ["-v"],
    "console": "integratedTerminal"
}
```

Y lo ejecutamos (sin poner Breakpoints):

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-vscode-21-test.png)  

Ahora vemos qué método de qué clase se está ejecutando

He modificado el test para incluir las funciones `setUp()` y `tearDown()` que se ejecutan al comienzo y al final de cada uno de los test dentro de la clase

```python
"""Simple test for the get_rars script"""

import unittest


class Test1(unittest.TestCase):
    """Initial tests"""

    # -- Se ejecuta antes de cualquier test
    def setUp(self):
        """Configurar el test"""
        print("-> Setup!!")

    # -- Se ejecuta al finalizar cada test
    def tearDown(self):
        """Limpiar el test"""
        print("->Fin!")

    # --- All the test methods defined should start with
    # --- the name "test"

    def test_msg1(self):
        """Testing1"""

        a = True
        self.assertTrue(a)

    def test_msg2(self):
        """Testing2"""

        a = 5
        b = 5
        self.assertEqual(a, b)


if __name__ == "__main__":
    unittest.main()

```

Al ejecutarlo esto es lo que se muestra:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-23-vscode-22-test.png)  

Este es el primer test unitario para `get_rars.py`. Simplemente se comprueba que la salida de la función main() sea la correcta. En el test se redirije la salida estándar y se lee en una variable, para compararla con la que debe ser

```python
"""Testing the get_rars modules"""

import unittest
from unittest.mock import patch
from io import StringIO


# -- Module to test
import get_rars as gr


class TestInitial(unittest.TestCase):
    """Initial tests"""

    # -- Redirect the standard output
    @patch("sys.stdout", new_callable=StringIO)
    def test_main_output(self, stdout):
        """Testing the output of the main function"""

        # -- Function to test
        gr.main()

        # -- Read its stdoutput
        output = stdout.getvalue()

        # -- Check the output
        self.assertEqual(output, "Hola...\n")


if __name__ == "__main__":
    unittest.main()
```

Cosas pendientes que todavía no se como hacer:
* Tener el test en un directorio separado... tengo lio con los paths...
* Utilizar el vscode para mostrar el resultado de los tests... no consigo que funcione

# Martes, 25-Junio-2024

## Test unitarios

Voy a leer esta documentación:
https://code.visualstudio.com/docs/python/testing

El problema está en la detección de los tests. En la ventana **output**, si seleccionamos **python** vemos lo que está ocurriendo:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-01-test.png)  

(En esta ventana me he llevao **output** a la parte derecha)  

> [!NOTE] 
> Para volver a lanzar la detección de los test hay que abrir la paleta (Ctrl+shift+P) y ejecutar **Test: Refresh Tests**

Estos son los mensaje de error de interés:

```
2024-06-25 20:25:19.965 [info] > ./.venv/bin/python -m pytest -p vscode_pytest --collect-only
2024-06-25 20:25:19.965 [info] cwd: .
2024-06-25 20:25:19.984 [error] /home/obijuan/Develop/icerv/.venv/bin/python: No module named pytest
[...]
```

OK... aunque no esté usando el framework pytest... parece que la extensión lo usa para detectar los tests... Lo que no se es como añadir los tests manualmente... que también se podría hacer....

OK... no vo ninguna opción para hacerlo manualmente... hay que pasar siempre un patrón para detectar los tests... Así que voy a instalar el pytest y a repetir todo...

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-02-test.png)  

Ahora síiiii!!! Ya me detecta el test. Ha detectado un test. Si ahora nos vamos a la zona de test vemos lo siguiente:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-03-test.png)  

En este caso sólo tenemos un único test: **test_main_output**, pero normalmente tendremos varios. Vemos que si tenemos abierto el fichero de los test en el editor nos aparece un botón de **play** verde en el test. Lo podemos ejecutar desde ahí. O tmbién le podemos dar al icono en la parte superior para ejecutar **todos** los test

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-04-test.png)  

Al ejecutar el test se nos marcan con un check verde, en diferentes lugares, que el test se ha ejecutado correctamente. También vemos el resultado en la consola. En este caso todo ha funcionado bien: el test se ha pasado

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-05-test.png)  

Si queremos borrar los resultados de los test, pinchamos en el icono de limpiar la ventana:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-06-test.png) 

Y todo se reinicia

La configuración de los test se encuentra en el fichero  `settings.json` en el directorio `.vscode`

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-07-test.png)  

```json
{
    "python.testing.unittestArgs": [
        "-v",
        "-s",
        ".",
        "-p",
        "test_*.py"
    ],
    "python.testing.pytestEnabled": false,
    "python.testing.unittestEnabled": true
}
```

El primer elemento es un array con los parámetros a pasar al módulo unitest en la línea de comandos. Esta es la descripción de cada grupo:
* '-v': Modo verboso
* "-s .": Ejecutar los test en el directorio actual (root)
* "-p test_*.py": Nombre de los tests a ejecutar

## Depurando los tests unitarios

Para depurar un test hacemos lo siguiente: ponemos al menos un breakpoint, y pinchamos en el icono de debug dentro de la parte de test (en la parte izquierda). También podemos usar el botón derecho en el botón verde de play en el editor de código del test:

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-08-test-debug.png)  

Se nos abre la parte de depuración, se para el programa en el breakpoint. Ya podemos depurar con normalidad!!

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-09-test-debug.png)  

## Test unitarios en directorio separado

Voy a ver cómo meter los tests en un directorio propio, para no mezclarlos con el resto de ficheros python. Creo el directorio `tests` y comienzo las pruebas

![](https://github.com/Obijuan/icerv/blob/main/wiki/Log/2024-06-25-vscode-10-test.png)  

¡Ya lo tengo funcionando! Según leo en la documentación, para que se detecten los test en la nueva carpeta `tests` hay que cambiarlo en el fichero `settings.json` y añair el fichero `__init.py__` (vacio) en la carpeta `tests`

Con este se refrescan los tests, los detecta y se ejecutan con normalidad

Lo mismo con la depuración de los tests...

Ya lo tengo todo listo para seguir implementando la utilidad **get_rars.py**


 

## TODO


