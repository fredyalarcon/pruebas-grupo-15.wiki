Durante la semana número uno, obtuvimos los siguientes resultados:
***

1. Se completó el documento de la definición de la estrategia definido para 8 semanas de trabajo.
2. Generación de pruebas de reconocimiento, para ello utilizamos el script llamado smart-monkey.cy.js, el cual se encuentra disponible en el repositorio de monkey-cypress.

Datos de entrada:
***
La prueba se realizó usando el script llamado smart-monkey.cy.js que se encuentra en el repositorio de monkey-cypress. La prueba fue ejecutada múltiples veces y el script fue ajustado para evitar encontrar los mismos errores de las ejecuciones anteriores.

const url = Cypress.config('baseUrl') || "http://localhost:2368/ghost/#/signin";

const appName = Cypress.env('appName')|| "ghost";

const events = Cypress.env('events')|| 1000;

const delay = Cypress.env('delay') || 100;

var seed = Cypress.env('seed');

**Resultados:**

***

Con 50 eventos:

Número de ejecuciones: 1
Ejecuciones completadas sin errores: 1
Tiempo total: 23 segundos
Incidentes encontrados: 0
Numero de errores del lado de cypress: 0
Con 200 eventos:

Número de ejecuciones: 1
Ejecuciones completadas sin errores: 1
Tiempo total: 1:38 minutos
Incidentes encontrados: 0
Numero de errores del lado de cypress: 0
Con 1000 eventos:

Número de ejecuciones: 9
Ejecuciones completadas sin errores: 0
Tiempo total: 1:30 horas
Incidentes encontrados: 2
Numero de errores del lado de cypress: 7
***
