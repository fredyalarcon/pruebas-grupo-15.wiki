### Análisis Monkeys vs Rippers

A partir del análisis con el uso de los Monkeys se puede concluir que si bien este es un tipo de pruebas rápidas, económicas y fáciles de utilizar a la vez presentan varias desventajas, debido a su naturaleza aleatoria se generan muchos eventos inválidos y la ejecución de pruebas puede quedarse atascada en una parte de la aplicación sin generar algún resultado, por lo tanto nosotros le encontramos valor en el caso de que deseemos identificar errores poco comunes que a una persona normalmente no se le ocurriría. Sin embargo, al detectar un error con pruebas aleatorias no siempre es fácil replicar los pasos para reproducir nuevamente el mismo.

En contra parte, los Rippers nos ofrecen una amplia cobertura de la aplicación, utilizando heurísticas de búsqueda que garantizan una amplia gama de los casos de prueba. Al igual que los Monkeys son fáciles de configurar e implementar pero requieren un conocimiento previo de la aplicación. Otra de las grandes ventajas que ofrecen los Rippers es la generación de datos de prueba manuales, que evitan que la aplicación se quede atascada en un punto. Los Rippers permiten almacenar toda la traza de las pruebas realizadas con ellos, por lo que los errores encontrados aquí son fácilmente replicables.

A continuación, encontraremos enlaces donde se detallaran las estrategias realizadas.

[Análisis Monkeys](Resultados-de-la-estrategia-para-la-semana-1)

[Análisis Rippers](Análisis_Rippers)

## Cypress

### Pros: 
* Cuanta con una buena documentación y foros para resolver los posibles issues. 
* La herramienta facilita la ejecución y detección de errores. 
* Tiene un buen rendimiento y no demanda muchos recursos de máquina.
* Permite usar una interfaz gráfica para ejecutar las pruebas
* Se pueden editar las pruebas en tiempo real durante la ejecución.

### Contras: 
* Encontramos errores con las cookies durante la ejecución de las pruebas.
* En la versión free existe una limitación en el número de ejecuciones de pruebas igual a 100.
* Es más estricto con el uso de selectores para encontrar elementos de la aplicación.
* La curva de aprendizaje es mayor al ser una herramienta de uso general.
* limitaciones en la versión free como generación de reportes y guardado en la nube.

# Resemble JS
## Pros
* Fácil de usar e instalar, sin generar inconvenientes en la configuración.
* Integración con otras herramientas, lo que permite una mayor funcionalidad y uso.
* Programación en JavaScript permite una fácil adaptación a las necesidades específicas de los proyectos.
 
## Contras
* El uso de JavaScript puede resultar un problema para usuarios con poco conocimiento técnico en programación.
* La comparación de imágenes es útil para la verificación visual, pero no es una garantía completa de la calidad y funcionalidad de la interfaz gráfica de una aplicación.
* En ocasiones puede presentar problemas con imágenes de alta resolución, aspecto que puede afectar la precisión de la comparación.