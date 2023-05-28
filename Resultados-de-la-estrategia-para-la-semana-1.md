**Durante la semana número uno, obtuvimos los siguientes resultados:**

1. Se realizó el documento de la definición de la estrategia para 8 semanas de trabajo.
2. Generación de pruebas de reconocimiento, para ello utilizamos el script llamado smart-monkey.cy.js, el cual se encuentra disponible en el repositorio de monkey-cypress.

## Datos de entrada:

La prueba se realizó usando el script llamado smart-monkey.cy.js que se encuentra en el repositorio de monkey-cypress. La prueba fue ejecutada múltiples veces y el script fue ajustado para evitar encontrar los mismos errores de las ejecuciones anteriores.

`const url = Cypress.config('baseUrl') || "http://localhost:2368/ghost/#/signin";`

`const appName = Cypress.env('appName')|| "ghost";`

`const events = Cypress.env('events')|| 1000;`

`const delay = Cypress.env('delay') || 100;`

`var seed = Cypress.env('seed');`

### Resultados:

**Con 50 eventos:**
Número de ejecuciones: 1
Ejecuciones completadas sin errores: 1
Tiempo total: 23 segundos
Incidentes encontrados: 0
Numero de errores del lado de cypress: 0

**Con 200 eventos:**
Número de ejecuciones: 1
Ejecuciones completadas sin errores: 1
Tiempo total: 1:38 minutos
Incidentes encontrados: 0
Numero de errores del lado de cypress: 0

**Con 1000 eventos:**
Número de ejecuciones: 9
Ejecuciones completadas sin errores: 0
Tiempo total: 1:30 horas
Incidentes encontrados: 2
Numero de errores del lado de cypress: 7

### Contras:
Eventos inválidos que rompen la prueba, pero la aplicación sigue funcionando sin error.
Como se puede ver en la siguiente imagen al no existir ningún elemento scrollable en el sitio en esta parte de la aplicación el evento ScrollTo genera un error, para prevenir esto se puede validar previamente que existan elementos scrollable antes de hacer esta acción. En nuestro caso usamos el parámetro option = {ensureScrollable: false} para evitar este error:
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/bddbc621-1a88-432b-b7fe-d296ad2fc298)

Otro caso encontrado es cuando se pasan valores incorrectos a los métodos del API de pruebas, nuevamente podemos ver que es un error del lado de la prueba y no en la aplicación bajo pruebas, en la siguiente imagen se puede ver un ejemplo de esto: 
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/e5da13a8-92ee-404a-9e72-128efa5773c5)

2. Eventos que producen errores, pero corresponden al comportamiento esperado de la aplicación:
Después de borrar las cookies del navegador y ejecutar el siguiente evento, la aplicación mostró la siguiente pantalla y denegó el acceso de todas las peticiones. Después de este resultado el evento de borrar cookies fue comentado para evitar llegar al mismo estado.
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/5b6bdfa6-92d7-4406-932a-26f2cb71c7d0)

3. Eventos en donde la prueba se atasca, para hacer que la prueba fuera capaz de navegar desde el login hasta la pantalla principal (dashboard) fue necesario incluir el siguiente código, pero hay casos en que el evento aleatorio genera la acción de logout y la aplicación vuelve a la pantalla de Loguin, luego de esto la prueba se queda generando eventos solo para esta pantalla.

`cy.get('input[name="identification"]').type('hmaury1@gmail.com')`

`cy.wait(500)`

`cy.get('input[name="password"]').type('Hola123456*#')`

`cy.wait(500)`

`cy.get('#ember12').click()`

`cy.wait(2000)`

4. Eventos de navegación a una pantalla en blanco, en estos casos la prueba sigue ejecutándose, pero no hay ningún elemento en pantalla para generar una nueva acción, consideramos que este caso no es un bug de la aplicación bajo pruebas porque no fue posible replicarlo.
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/7445b27e-e722-4f76-8e03-64e11e7c6eb5)

5. Numero alto de eventos inválidos, la aleatoriedad puede generar muchos eventos invalidad de manera consecutiva y hacer que la prueba no sea tan eficaz.

6. Error en el navegador después de 10 minutos de ejecución de las pruebas:
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/f54ed281-9acd-4b5d-ba2a-29e7637eedda)

Pros:
1. Las pruebas de reconocimiento aleatorias permiten encontrar errores raros en la aplicación.
2. No es costoso preparar el script para las pruebas de reconocimiento aleatorias.
3. Es rápido y fácil ejecutar el monkey.
4. Facilita la prueba en diferentes tamaños de resolución y diferentes browsers. 

### Incidentes:
Error en consola luego de escribir la primera letra en el campo de búsqueda. Excepción no controlada. https://github.com/hmauryuniandes/pruebas-automatizadas/issues/1
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/697e3610-6059-4028-9a33-5bf1068ac8b1)

No se puede navegar atrás desde la pantalla Code Injection en resolución media luego de haber editado el contenido. También genera un error en consola. https://github.com/hmauryuniandes/pruebas-automatizadas/issues/2
![image](https://github.com/fredyalarcon/pruebas-grupo-15/assets/124097969/b8639483-84a3-4c94-ac8f-4f970f75da6e)



