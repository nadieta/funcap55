# FUNCAP55 — Qüestionari de Capacitat Funcional / Cuestionario de Capacidad Funcional / Functional Capacity Questionnaire

[Català](#català) | [Español](#español) | [English](#english)

---

## Català

Eina web estàtica, gratuïta, accessible i sense emmagatzematge de dades dissenyada per facilitar l'emplenament del qüestionari **FUNCAP55** a la consulta mèdica o per part de pacients abans de la seva revisió anual, generant un informe clínic llest per imprimir o desar en PDF.

### Característiques principals
- **Disseny accessible i de baixa fatiga visual:** Permet alternar entre lectura pas a pas per blocs temàtics (A–H) o vista completa de les 55 preguntes, ajustar la mida de la tipografia (normal, gran i molt gran), activar el mode d'alt contrast i consultar aclariments breus a cada ítem.
- **Càlcul clínic determinista:** Calcula automàticament les mitjanes per domini (0,00 a 6,00) i la puntuació global, contemplant l'exclusió protocol·lària de l'ítem de conducció (**P39**) quan no aplica, dibuixant el perfil visual en SVG i generant un informe clínic formatat en A4.

### Privacitat i seguretat
- **100 % local:** Tots els càlculs, gràfics i la generació de l'informe s'executen exclusivament a la memòria RAM del navegador de l'usuari.
- **Zero retenció de dades:** No existeixen servidors *backend*, bases de dades, *cookies*, `localStorage` ni `sessionStorage`. En tancar o recarregar la pestanya s'esborra tot el contingut.
- **Bloqueig de comunicacions sortints (CSP):** Incorpora `Content-Security-Policy: connect-src 'none'; form-action 'none';` per impedir qualsevol petició de xarxa sortint un cop carregada la pàgina.

### Autoria i llicències
- **Instrument original (CC BY 4.0):** El qüestionari **FUNCAP55** i la seva metodologia de puntuació són obra intel·lectual de **K. Sommerfelt, T. Schei i A. Angelsen (2023, 2024)**, publicats en accés obert a *Journal of Translational Medicine* sota llicència **Creative Commons Reconeixement 4.0 Internacional (CC BY 4.0)**:
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2023). *Development and validation of a new tool to assess functional capacity in myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS): FUNCAP55 and FUNCAP27*. Journal of Translational Medicine, 21, 764. https://doi.org/10.1186/s12967-023-04615-w
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2024). *Assessing the temporal stability of functional capacity in patients with myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS)*. Journal of Translational Medicine, 22, 421. https://doi.org/10.1186/s12967-024-05226-3
- **Codi d'aquesta aplicació web (GNU GPL-3.0):** El codi font d'aquesta adaptació web es distribueix de forma gratuïta i sense ànim de lucre sota llicència **GNU GPL-3.0** (`LICENSE`), mentre que el qüestionari original **FUNCAP55** i la seva baremació romanen sota llicència **CC BY 4.0** dels seus autors originals. Aquesta implementació no reclama autoria, patent ni aval oficial dels autors de l'estudi original.

---

## Español

Herramienta web estática, gratuita, accesible y sin almacenamiento de datos diseñada para facilitar la cumplimentación del cuestionario **FUNCAP55** en consulta médica o por parte de pacientes antes de su revisión anual, generando un informe clínico listo para imprimir o guardar en PDF.

### Características principales
- **Diseño accesible y de baja fatiga visual:** Permite alternar entre lectura paso a paso por bloques temáticos (A–H) o vista completa de las 55 preguntas, ajustar el tamaño de tipografía (normal, grande y muy grande), activar el modo de alto contraste y consultar aclaraciones breves en cada ítem.
- **Cálculo clínico determinista:** Calcula automáticamente las medias por dominio (0,00 a 6,00) y la puntuación global, contemplando la exclusión protocolaria del ítem de conducción (**P39**) cuando no aplica, dibujando el perfil visual en SVG y generando un informe clínico formateado en A4.

### Privacidad y seguridad
- **100 % local:** Todos los cálculos, gráficos y la generación del informe se ejecutan exclusivamente en la memoria RAM del navegador del usuario.
- **Cero retención de datos:** No existen servidores *backend*, bases de datos, *cookies*, `localStorage` ni `sessionStorage`. Al cerrar o recargar la pestaña se borra todo el contenido.
- **Bloqueo de comunicaciones salientes (CSP):** Incorpora `Content-Security-Policy: connect-src 'none'; form-action 'none';` para impedir cualquier petición de red saliente una vez cargada la página.

### Autoría y licencias
- **Instrumento original (CC BY 4.0):** El cuestionario **FUNCAP55** y su metodología de puntuación son obra intelectual de **K. Sommerfelt, T. Schei y A. Angelsen (2023, 2024)**, publicados en acceso abierto en *Journal of Translational Medicine* bajo licencia **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**:
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2023). *Development and validation of a new tool to assess functional capacity in myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS): FUNCAP55 and FUNCAP27*. Journal of Translational Medicine, 21, 764. https://doi.org/10.1186/s12967-023-04615-w
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2024). *Assessing the temporal stability of functional capacity in patients with myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS)*. Journal of Translational Medicine, 22, 421. https://doi.org/10.1186/s12967-024-05226-3
- **Código de esta aplicación web (GNU GPL-3.0):** El código fuente de esta adaptación web se distribuye de forma gratuita y sin ánimo de lucro bajo licencia **GNU GPL-3.0** (`LICENSE`), mientras que el cuestionario original **FUNCAP55** y su baremación permanecen bajo licencia **CC BY 4.0** de sus autores originales. Esta implementación no reclama autoría, patente ni aval oficial de los autores del estudio original.

---

## English

Static, free, accessible, zero-data-storage web tool designed to facilitate completing the **FUNCAP55** questionnaire during medical consultations or by patients prior to their annual review, generating a clinical report ready to print or save as a PDF.

### Key Features
- **Accessible, low-visual-fatigue design:** Switch between step-by-step reading by thematic domains (A–H) or a full view of all 55 questions, adjust font size (normal, large, extra-large), enable high-contrast mode, and view brief clinical clarifications for each item.
- **Deterministic clinical scoring:** Automatically calculates domain averages (0.00 to 6.00) and the global score, accounting for the protocol exclusion of the driving item (**P39**) when not applicable, rendering an SVG visual profile, and generating an A4-formatted clinical report.

### Privacy & Security
- **100% local execution:** All calculations, charts, and report generation run exclusively in the user's browser RAM.
- **Zero data retention:** No backend servers, databases, cookies, `localStorage`, or `sessionStorage`. Closing or reloading the tab completely erases all input.
- **Outbound network blocking (CSP):** Includes `Content-Security-Policy: connect-src 'none'; form-action 'none';` to prevent any outbound network requests once the page has loaded.

### Authorship & Licenses
- **Original instrument (CC BY 4.0):** The **FUNCAP55** questionnaire and its scoring methodology are the intellectual work of **K. Sommerfelt, T. Schei, and A. Angelsen (2023, 2024)**, published open-access in *Journal of Translational Medicine* under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license:
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2023). *Development and validation of a new tool to assess functional capacity in myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS): FUNCAP55 and FUNCAP27*. Journal of Translational Medicine, 21, 764. https://doi.org/10.1186/s12967-023-04615-w
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2024). *Assessing the temporal stability of functional capacity in patients with myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS)*. Journal of Translational Medicine, 22, 421. https://doi.org/10.1186/s12967-024-05226-3
- **Source code of this web application (GNU GPL-3.0):** The source code of this web adaptation is distributed free of charge and on a non-profit basis under the **GNU GPL-3.0** license (`LICENSE`), while the original **FUNCAP55** questionnaire and its scoring system remain under the **CC BY 4.0** license of their original authors. This implementation claims no authorship, patent, or official endorsement from the authors of the original study.
