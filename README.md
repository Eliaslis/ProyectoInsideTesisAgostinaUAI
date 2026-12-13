# Inside · Defensa de tesis

Presentación animada en HTML para la defensa de la tesis **"La identidad visual como herramienta de capacitación interna"**, de la Licenciatura en Diseño Gráfico de la UAI.

El trabajo diseña un sistema de comunicación visual para Inside, una PYME argentina de servicios tecnológicos.

- **Autora:** Agostina Lischinsky
- **Tutora:** Mara Tornini
- **Año:** 2026

## Contenido

La presentación funciona como un deck de diapositivas a pantalla completa y se divide en cinco secciones, que aparecen como pestañas en la cabecera:

| Sección | Diapositivas |
| --- | --- |
| Introducción | Inside, problemática, objetivos |
| Marca | Marca anterior, construcción del logo, antes y después, color, tipografía |
| Aplicaciones | Papelería tradicional, piezas especiales, redes sociales |
| Capacitación | Sitio web, portal del empleado, sistema de ilustraciones, videotutoriales, guía de instalación |
| Conclusión | Cierre de la tesis |

Al final hay un anexo con los tres videotutoriales completos: cámaras de seguridad, fibra óptica y cable de red.

## Cómo verla

Abrí `index.html` en un navegador. No hace falta servidor ni conexión a internet, porque las imágenes, los videos y las tipografías van dentro del archivo.

```bash
xdg-open index.html     # Linux
open index.html         # macOS
```

El archivo pesa unos 29 MB, así que con datos móviles puede tardar en cargar.

## Controles

**Computadora**

| Acción | Teclas |
| --- | --- |
| Avanzar | `→`, `Espacio`, `Enter`, `Av Pág` o clic |
| Volver | `←`, `Re Pág` o `Retroceso` |
| Pantalla completa | `F` |
| Volver al inicio | `Inicio` |

**Celular y tablet**

| Acción | Gesto |
| --- | --- |
| Avanzar | Deslizar a la izquierda o tocar la pantalla |
| Volver | Deslizar a la derecha o tocar el borde izquierdo |
| Botones | Anterior, pantalla completa y siguiente, abajo a la derecha |

Conviene ver la presentación con el teléfono en horizontal. En vertical aparece un aviso para girarlo, con la opción de seguir igual. En Android, el botón de pantalla completa además deja la pantalla fija en horizontal. Safari en iPhone no permite pantalla completa, así que ahí ese botón no aparece.

## Cómo está hecha

- Es un único archivo, `index.html`, con HTML, CSS y JavaScript sin dependencias.
- Las diapositivas están diseñadas sobre un escenario de 1920 × 1080 px que se escala para entrar en cualquier pantalla sin recortarse. El fondo de la diapositiva cubre el espacio sobrante, así que no quedan bandas negras.
- Las imágenes y los videos están embebidos en base64 en el objeto `window.EMB`. La función `A()` resuelve las rutas `assets/img/...` contra ese objeto.
- Las animaciones (el punto naranja que viaja entre diapositivas, la construcción del logo, los sliders y los contadores) están hechas con transiciones CSS, Web Animations y SVG dibujado en vivo.
