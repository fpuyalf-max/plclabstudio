# plclabstudio
Suite interactiva para aprender a entender y programar PLC
# PLC Lab Studio

Entrenador web de lógica **IEC 61131-3** orientado a estudiantes y profesionales de automatización.

Aprende y practica **Ladder (LD)** con scan en tiempo real, traducción a **ST / FBD / IL**, simulación de proceso 2D, retos guiados y asistente IA.

---

## Características

- **Editor Ladder** con contactos NO/NC, bobinas, OR paralelo, TON, TOF, TP, CTU, CTD y R_TRIG
- **Scan real** cada 100 ms con monitor de entradas/salidas
- **Vista de proceso 2D**: depósito + bomba y cinta con sensor
- **Traducción automática** LD → Structured Text, FBD e Instruction List
- **Perfiles**: Estudiante (lecciones y retos) y Profesional (guías SCADA, tags, checklist)
- **Ejemplo listo**: línea de llenado (bomba → retardo → cinta → conteo → FULL)
- **Asistente IA**: insertar redes típicas y revisar fallos habituales
- **Proyectos**: guardar, exportar e importar JSON
- **PWA**: se puede añadir a la pantalla de inicio en iPhone/Android

---

## Cómo usarlo

### Opción rápida
1. Abre el archivo `index.html` en el navegador (o pégalo en CodePen, panel HTML).
2. Elige perfil **Estudiante** o **Profesional**.
3. Carga el ejemplo **Línea de llenado** o crea tu propia lógica.

### Publicar con GitHub Pages
1. Sube este repositorio a GitHub.
2. Renombra el HTML principal a `index.html` si aún no lo está.
3. En el repo: **Settings → Pages → Deploy from branch** (`main`, carpeta `/` o `/docs`).
4. En unos minutos tendrás una URL pública, por ejemplo:  
   `https://tu-usuario.github.io/plc-lab-studio/`

En Safari (iPhone): **Compartir → Añadir a pantalla de inicio**.

---

## Estructura del proyecto

```
plc-lab-studio/
├── index.html      # App completa (un solo archivo)
└── README.md       # Este archivo
```

Todo el código está en un único HTML autocontenido (CSS + JavaScript incluidos). No requiere build ni dependencias externas obligatorias.

---

## Feedback y contacto

¿Bugs, ideas o mejoras?

**Correo de feedback:** [plclabstudio.feedback@outlook.com](mailto:plclabstudio.feedback@outlook.com)

Se agradece cualquier comentario de estudiantes, docentes o profesionales de planta.

---

## Estado del proyecto

Versión **1.0** — entrenador funcional con lógica, proceso, retos, biblioteca y exportación.

Roadmap orientativo:
- Ampliar escenas de proceso
- Más ejemplos industriales
- Mejoras de UX móvil
- Posible versión en tiendas a medio plazo

---

## Licencia

Uso educativo y profesional permitido.  
Si redistribuyes o publicas una versión derivada, se agradece mantener la referencia a PLC Lab Studio y el correo de feedback.

---

Hecho para aprender automatización de verdad: de la teoría al scan, y del scan a la planta.
