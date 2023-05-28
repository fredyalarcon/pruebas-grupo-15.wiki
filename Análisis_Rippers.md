## Pruebas de Exploración Sistemática (Rippers)
De acuerdo con la investigación presentada en el artículo "GUI Ripping: Reverse Engineering of Graphical User Interfaces for Testing" por Atif Memon, Ishan Banerjee y Adithya Nagarajan (2003), se define el término "ripper" como un método de ingeniería inversa utilizado para extraer información y estructuras de una interfaz gráfica de usuario (GUI). El objetivo principal del ripper es facilitar el proceso de pruebas de software al permitir que los testers creen casos de prueba de manera automatizada a partir de la información extraída de la GUI.

Los rippers son herramientas muy útiles en el proceso de pruebas de software ya que permiten la automatización de la exploración de interfaces gráficas de usuario (GUI), lo que puede ahorrar tiempo y recursos. Al utilizar un ripper, se pueden descubrir características y comportamientos inesperados o no deseados en una GUI, lo que permite a los probadores de software encontrar y corregir errores más rápidamente. Además, los rippers pueden utilizarse para generar conjuntos de datos de prueba para la evaluación de la calidad de la GUI, lo que puede ayudar a identificar problemas en el rendimiento y la usabilidad de la aplicación.

Para nuestro caso de estudio se utilizo la herramienta RIPuppet, propiedad de TheSoftwareDesignLab y disponible en https://github.com/TheSoftwareDesignLab/RIPuppetCoursera.

Se presentaron algunas dificultades al momento de la instalación, por temas de versiones de las dependencias. Sin embargo, una vez superados, la aplicación es fácil de utilizar y la información que se puede extraer de ella es muy útil.

La herramienta hace una exploración en profundidad de cada una de las opciones presentes en la interfaz gráfica. La herramienta permite la generación de datos de prueba, y debido a que la pantalla inicial es un login, fue necesario crear una función que realizará el registro antes de iniciar con la exploración. Si no existiese esta posibilidad de ingresar datos específicos (no aleatorios), la exploración se limitaría a la pagina inicial de login. La exploración de funcionalidades con el ripper es significativamente mas sencilla respecto a la que se puede hacer con un Monkey, los eventos son mas controlados, y se obtienen informes mas completos sobre el desempeño general de la aplicación, sin contar ademas con que es posible generar un modelo con las diferentes vistas y transiciones.

Debido a su carácter automatizado, permite cubrir mayor cantidad de codigo, que con pruebas de exploración manual, y con un esfuerzo menor para el ingeniero encargado de las pruebas.

A pesar de que en la teoría se dice que uno de los problemas que se pueden tener con los rippers se relaciona con grandes tiempos de ejecución, en el ejercicio realizado, se logro una exploración completa de la pagina en tiempos muy razonables.

En resumen, el equipo considera que los rippers son herramientas muy útiles y fáciles de utilizar en diversos contextos, que agregan valor al proceso de pruebas, y por tanto a la calidad del software con el que se trabaja.

### Pruebas realizadas
A continuación, se muestran algunas capturas de pantalla resultado de la ejecución del Ripper
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/9b672203-7b6d-4fe9-9cb2-8c8a2d9b56c7)
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/fe4448a9-91dc-4c46-aee4-98669ee198d4)
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/ec705742-2f97-4da8-8300-255511eca797)
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/d5f786f3-ec90-455f-8945-ea5b9e5754b1)
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/a1ac11bf-ffd7-4e4e-881e-4fe83ed5897f)
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/f28db8b7-b687-4cc9-8cf9-e2adccb0d2b7)

**Reportes**

La ejecución del Ripper genera reportes en formatos html que integra todas las pruebas ejecutas con el Ripper. A continuación, un ejemplo de un reporte generado con la herramienta:
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/b2ca6e9d-dc7c-434a-8db2-5c423ae820a4)
Cada uno de los puntos en la imagen anterior permite obtener información con referencia a la prueba y su respectivo estado. El siguiente es un ejemplo del estado 16
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/af369098-f91c-4924-9b7e-2f1a3cb79529)
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/3c706065-49c5-49b6-a22b-5f80e60f8e70)


