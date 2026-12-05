# Cuestionario de Capacidad Funcional FUNCAP55 (Implementación Web Accesible)

Herramienta web estática, gratuita, accesible y sin almacenamiento de datos diseñada para facilitar la cumplimentación del cuestionario **FUNCAP55** en consulta médica o por parte de pacientes antes de su revisión anual, generando un informe clínico listo para imprimir o guardar en PDF.

## Características principales
- **Diseño accesible y de baja fatiga visual:** Permite alternar entre lectura paso a paso por bloques temáticos (A–H) o vista completa de las 55 preguntas, ajustar el tamaño de tipografía (normal, grande y muy grande), activar el modo de alto contraste y consultar aclaraciones breves en cada ítem.
- **Cálculo clínico determinista:** Calcula automáticamente las medias por dominio (0,00 a 6,00) y la puntuación global, contemplando la exclusión protocolaria del ítem de conducción (**P39**) cuando no aplica, dibujando el perfil visual en SVG y generando un informe clínico formateado en A4.

## Privacidad y seguridad
- **100 % local:** Todos los cálculos, gráficos y la generación del informe se ejecutan exclusivamente en la memoria RAM del navegador del usuario.
- **Cero retención de datos:** No existen servidores *backend*, bases de datos, *cookies*, `localStorage` ni `sessionStorage`. Al cerrar o recargar la pestaña se borra todo el contenido.
- **Bloqueo de comunicaciones salientes (CSP):** Incorpora `Content-Security-Policy: connect-src 'none'; form-action 'none';` para impedir cualquier petición de red saliente una vez cargada la página.

## Autoría y licencia del instrumento original
## Autoría y licencias
- **Instrumento original (CC BY 4.0):** El cuestionario **FUNCAP55** y su metodología de puntuación son obra intelectual de **K. Sommerfelt, T. Schei y A. Angelsen (2023, 2024)**, publicados en acceso abierto en *Journal of Translational Medicine* bajo licencia **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**:
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2023). *Development and validation of a new tool to assess functional capacity in myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS): FUNCAP55 and FUNCAP27*. Journal of Translational Medicine, 21, 764. https://doi.org/10.1186/s12967-023-04615-w
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2024). *Assessing the temporal stability of functional capacity in patients with myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS)*. Journal of Translational Medicine, 22, 421. https://doi.org/10.1186/s12967-024-05226-3
- **Código de esta aplicación web (GNU GPL-3.0):** El código fuente de esta adaptación web se distribuye de forma gratuita y sin ánimo de lucro bajo licencia **GNU GPL-3.0** (`LICENSE`), mientras que el cuestionario original **FUNCAP55** y su baremación permanecen bajo licencia **CC BY 4.0** de sus autores originales. Esta implementación no reclama autoría, patente ni aval oficial de los autores del estudio original.Esta web es una implementación técnica independiente, gratuita y sin ánimo de lucro puesta a disposición únicamente como herramienta de apoyo; no reclama autoría, patente ni aval oficial de los autores originales.
