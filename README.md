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
  - Sommerfelt, K., Schei, T., & Angelsen, A. (2023). *Development and validation of a new tool to assess functional capacity in myalgic encephalomyelitis/chronic fatigue syndrome (ME/CFS): FUNCAP55 and FUNCAP27*. Journal of Translational
