Prompt 01. Generación de recursos gráficos 
Objetivo: Optimizar el tiempo de la prueba pidiendo a la IA que genere las imagénes que 
debe contener la páginas 

Prompt exact: Haz como si fueras un diseñador gráfico y un desarrollador frontend, diseña la siguiente imagen con esta misma línea de estilo y paleta de colores.

La IA generó dos recursos: un logotipo con una V geométrica acompañada de símbolos de código y el nombre Valhalla; y una imagen cinematográfica de una mujer programando frente a varios monitores con elementos relacionados con auditoría y seguridad informática.

Se conservaron ambas imagenes, ya que sigue perfectamente la paleta de colores de la página 

Propmt 02. Corrección del formulario de suscripción
Objetivo: Solucionar un problema de estilos CSS en el campo de correo electrónico del formulario de suscripción del Hero.

Consulta realizada a la IA: Se compartieron capturas de pantalla del diseño de referencia y del resultado obtenido, junto con los fragmentos de código HTML y CSS. Se preguntó por qué no se aplicaba correctamente border-radius al campo de correo.

Respuesta de la IA: Identificó una inconsistencia entre el selector CSS input[type="email"] y el atributo HTML type="text"]. Recomendó cambiar el tipo de input a email y explicó cómo utilizar un contenedor flex con bordes redondeados para conseguir el diseño ovalado de la referencia.

Solución aplicada: Se corrigió el atributo del input y se ajustaron los estilos CSS para integrar el campo de correo y el botón de suscripción dentro de un mismo contenedor con forma de píldora.

Prompt 03. Implementación de preguntas frecuentes desplegables (FAQ)
Implementar una sección de preguntas frecuentes (FAQ) en la landing page de Valhalla,ya que en ningún ejercicio asignado en el riwi moodle o en simulacros pude conocer como se hacían estas preguntas desplegables, accedí a la IA. 
Actúa como desarrollador frontend especializado en HTML y CSS.
Explícame cómo implementar una sección de preguntas frecuentes (FAQ) desplegables para mi landing page de Valhalla.
Necesito que las preguntas se puedan expandir y contraer al hacer clic, mostrando sus respectivas respuestas.
Utiliza HTML semántico y CSS, preferiblemente sin JavaScript. Explícame cómo funcionan las etiquetas utilizadas 

La IA recomendó utilizar las etiquetas nativas <details> y <summary> para construir un acordeón de preguntas frecuentes sin necesidad de JavaScript.
También proporcionó una estructura HTML para organizar las preguntas y sus respuestas, junto con estilos CSS para personalizar las tarjetas, eliminar los indicadores predeterminados del navegador y agregar un símbolo visual de apertura y cierre.


Estas dos estiquetas si las había visto para el menú desplegable sin necesidad de JavaScrip, pero no sabía como implementarlas para otra funcionalida, como esta de las preguntas. 

Prompt 04 Implementación de la sección de testimonios y carrusel
Solicité orientación para estructurar la sección de testimonios, organizar las tarjetas. También consulté cómo conseguir el comportamiento de navegación del carrusel respetando la restricción de no utilizar JavaScript.

La IA aclaró que los enlaces utilizados inicialmente solo permitían navegar hacia la misma sección y que, por tanto, no constituían un carrusel funcional.