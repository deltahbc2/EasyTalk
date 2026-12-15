<p align="center">
  <img src="docs/readme/banner.jpg" alt="EasyTalk — Comunicación sin barreras" width="100%" />
</p>

<h1 align="center">EasyTalk</h1>

<p align="center">
  Comunicación asistida para personas no verbales mediante tarjetas visuales, un prototipo ESP32 y mensajes por Telegram.
</p>

<p align="center">
  <a href="https://deltahbc2.github.io/EasyTalk/"><strong>Ver demo en vivo</strong></a>
  ·
  <a href="https://github.com/deltahbc2/EasyTalk">Código fuente</a>
  ·
  <a href="LICENSE">Licencia MIT</a>
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111" />
  <img alt="Arduino" src="https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" />
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-telegram-2091f9?style=flat-square&logo=espressif&logoColor=white" />
</p>

EasyTalk nació en **HackaTec 2025** como una solución para facilitar la comunicación de personas con dificultades o ausencia del habla. El proyecto combina una landing informativa, un sistema de tarjetas visuales, un prototipo físico basado en ESP32 y el envío de mensajes a Telegram para conectar a la persona con su cuidador o acompañante.

## Capturas

<table>
  <tr>
    <td width="50%">
      <img src="docs/readme/landing.jpg" alt="Landing de EasyTalk" width="100%" />
      <br />
      <strong>Landing del proyecto</strong>
      <br />
      Presentación, propuesta de valor y acceso a la demo.
    </td>
    <td width="50%">
      <img src="docs/readme/propuesta.jpg" alt="Propuesta y prototipo de EasyTalk" width="100%" />
      <br />
      <strong>Propuesta innovadora</strong>
      <br />
      Comunicación asistida con componentes accesibles.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/readme/tecnologias.jpg" alt="Tecnologías utilizadas en EasyTalk" width="100%" />
      <br />
      <strong>Tecnologías</strong>
      <br />
      Web, electrónica y APIs trabajando en conjunto.
    </td>
    <td width="50%">
      <img src="docs/readme/equipo.jpg" alt="Equipo de EasyTalk" width="100%" />
      <br />
      <strong>Equipo</strong>
      <br />
      Estudiantes y asesora del Instituto Tecnológico de Nuevo León.
    </td>
  </tr>
</table>

## El problema

La comunicación de necesidades básicas puede volverse un reto para personas no verbales y para quienes las acompañan. Las alternativas existentes a veces son costosas, poco portables o requieren una curva de aprendizaje alta.

EasyTalk propone una interfaz visual sencilla apoyada por tecnología de bajo costo:

- **Expresión clara:** tarjetas con necesidades, personas y tipos de dolor.
- **Respuesta inmediata:** mensajes enviados por Telegram.
- **Acceso simple:** una interfaz web intuitiva y un prototipo físico accesible.
- **Escalabilidad:** la misma arquitectura puede adaptarse a otros contextos de cuidado.

## Características

- Landing responsive con secciones de problema, solución, tecnología, equipo y contacto.
- Tarjetas visuales para necesidades básicas, personas y dolor.
- Carrusel de integrantes del equipo.
- Asistente virtual integrado en la página.
- Métricas e indicadores visuales del proyecto.
- Prototipo físico basado en ESP32.
- Integración con Telegram mediante `UniversalTelegramBot`.
- Código listo para ejecutarse en Arduino IDE / PlatformIO.

## Cómo funciona

1. **La persona elige una necesidad:** agua, comida, baño, compañía o dolor, mediante tarjetas visuales o botones.
2. **El dispositivo procesa la selección:** el prototipo ESP32 toma la entrada y prepara el mensaje.
3. **Telegram entrega la alerta:** el cuidador recibe la necesidad sin necesidad de interpretar señales ambiguas.
4. **La comunicación continúa:** el sistema puede extenderse con nuevas tarjetas, categorías y respuestas.

> El firmware incluido es una base funcional de conectividad y mensajería. La lectura de botones, la pantalla y el envío dinámico de cada tarjeta son el siguiente paso natural del prototipo.

## Stack

| Área | Tecnologías |
| --- | --- |
| Frontend | HTML5, CSS3, JavaScript |
| Estilos | Tailwind CSS (CDN), CSS personalizado, Google Fonts |
| Visualización | Chart.js |
| Iconografía | Font Awesome |
| Prototipo físico | Arduino C++, ESP32 |
| Mensajería | Telegram Bot API, UniversalTelegramBot |
| Asistente virtual | API de chat integrada en la landing |
| Deploy | GitHub Pages |

## Estructura del proyecto

```text
index.html          Landing principal y secciones del proyecto
styles.css          Diseño visual, responsive y componentes
main.js             Navegación, carrusel, chatbot y animaciones
Hackatec.ino        Firmware base para ESP32 y Telegram
Imagenes/           Fotos, logo y recursos del prototipo
Tarjetas/           Tarjetas visuales de comunicación
docs/readme/        Banner y capturas usadas en este README
```

## Prototipo físico

El prototipo busca ser una ayuda tangible, no solo una página web:

- ESP32 como controlador principal.
- Conexión a WiFi.
- Bot de Telegram mediante `UniversalTelegramBot`.
- Estructura de mensajes para necesidades, personas y dolores.
- Base para conectar botones físicos, pantalla y tarjetas impresas.

### Tarjetas visuales

<p align="center">
  <img src="Tarjetas/Agua.png" alt="Tarjeta Agua" width="24%" />
  <img src="Tarjetas/Comida.png" alt="Tarjeta Comida" width="24%" />
  <img src="Tarjetas/Dolorcabeza.png" alt="Tarjeta Dolor de cabeza" width="24%" />
</p>

## Desarrollo local

El sitio es estático y no necesita un proceso de build. Para evitar problemas con rutas y recursos, sírvelo con un servidor local:

```bash
# Opción 1: Python
python -m http.server 8000

# Opción 2: Node.js
npx serve .
```

Abre `http://localhost:8000`.

### Arduino / ESP32

1. Instala el soporte de ESP32 en Arduino IDE.
2. Instala la librería `UniversalTelegramBot`.
3. Configura tus propias credenciales de WiFi y Telegram.
4. Abre `Hackatec.ino`, compila y carga el firmware en la placa.

## Seguridad

- Mantén las credenciales de WiFi, Telegram y del asistente virtual fuera del código fuente.
- Usa variables de entorno, un archivo local ignorado por Git o un backend intermedio.
- Rota cualquier clave que haya sido compartida en texto plano.

## Equipo

- César Oliva — Ing. Sistemas Computacionales
- André Anzures — Ing. Sistemas Computacionales
- Sergio Acosta — Ing. Sistemas Computacionales
- Oscar Santiago — Ing. Sistemas Computacionales
- Anayenci Montemayor — Ing. Gestión Empresarial
- Laura Gómez — Dra. en Computación (Asesora)

## Reconocimientos

Proyecto desarrollado por **DeltaHBC** para **HackaTec 2025** en el **Instituto Tecnológico de Nuevo León**, con enfoque en soluciones tecnológicas de impacto social.

## Licencia

Distribuido bajo la licencia MIT. Consulta [`LICENSE`](LICENSE).

---

<p align="center">
  <strong>EasyTalk</strong> · Tecnología que abre puertas a la comunicación.
</p>
