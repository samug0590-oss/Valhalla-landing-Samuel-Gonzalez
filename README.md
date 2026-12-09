# Valhalla Landing

## Coder
-Samuel Gonzalez Lopez
-Clan: Nakamoto
-Cohorte: C8+

### Enlaces
-Repositorio: https://github.com/samug0590-oss/Valhalla-landing-Samuel-Gonzalez.git
-Sitio publicado: https://samug0590-oss.github.io/Valhalla-landing-Samuel-Gonzalez/

### Capturas

-Movil:
![Captura de la pantalla de Valhalla mobile](./assets/img/capturaMovil1.png)
![Captura de la pantalla de Valhalla mobile](./assets/img/capturaMovil2.png)
![Captura de la pantalla de Valhalla mobile](./assets/img/capturaMovil3.png)

-Escritorio:
![Captura de la pantalla de Valhalla escritorio](./assets/img/capturaMonitor1.png)
![Captura de la pantalla de Valhalla escritorio](./assets/img/capturaMonitor2.png)
![Captura de la pantalla de Valhalla escritorio](./assets/img/capturaMonitor3.png)
![Captura de la pantalla de Valhalla escritorio](./assets/img/capturaMonitor4.png)

-Validacion W3C:
![Captura de la pantalla de validacion w3c Valhalla index.html](./assets/img/w3c.png)

### Decisiones tecnicas

#### Decision 1
¿Qué hice?
Desarrollé primero los estilos para dispositivos móviles y utilicé una media query @media (min-width: 913px) para adaptar la página a escritorio.

¿Por qué lo hice?
Porque permite construir una experiencia funcional en pantallas pequeñas y posteriormente aprovechar el espacio disponible en pantallas grandes.

¿Qué puedes destacar?
- Las imágenes se ocultan en dispositivos móviles y aparecen en escritorio.
- La navegación y las secciones cambian su distribución según el tamaño de pantalla.
- Se utiliza un breakpoint de 913px.

#### Decision 2
¿Qué hice?
Utilicé Flexbox para distribuir elementos en una dimensión y CSS Grid para organizar secciones con varias columnas.

¿Por qué lo hice?
Porque ambas herramientas permiten crear distribuciones flexibles sin depender de posiciones fijas o tamaños rígidos.

¿Qué puedes destacar?
- Grid permite organizar las secciones Nosotros y Servicios en dos columnas.
- Flexbox permite distribuir la navegación, los botones y las tarjetas.
- Las tarjetas de testimonios utilizan una distribución de tres columnas en escritorio.

#### Decision 3
¿Qué hice?
Definí variables globales dentro de :root para almacenar los colores principales del sitio.

Por ejemplo:
:root {
    --color-bg: #0D121C;
    --color-surface: #1C2333;
    --color-accent: #D6F98A;
    --color-text: #FFFFFF;
    --color-muted: #8A93A6;
}

¿Por qué lo hice?
Para centralizar los valores de diseño y facilitar modificaciones sin tener que buscar y reemplazar colores manualmente en todo el CSS.

¿Qué puedes destacar?
- Consistencia en la identidad visual.
- Facilidad para realizar cambios.
- Mejor organización y mantenimiento del código.

### Plus realizado
Ninguno

### Declaraciones del uso de la IA
-Modelo: Gemini (motor de busqueda de google)
-Uso: cosas puntuales y propiedades especificas de css: media, focus, target

### Retos encontrados y como los solucione
Problema:
Al adaptar la sección de Servicios a escritorio, los elementos de la columna izquierda quedaban demasiado separados entre sí, generando espacios vacíos y afectando la presentación visual.

Solución:
Agrupé la etiqueta, el título y la descripción dentro de un contenedor llamado .servicesIntro. Después utilicé CSS Grid para distribuir ese contenedor en una columna y las tarjetas de servicios en otra.

Resultado:
Conseguí una distribución más equilibrada, mejor organización del contenido y una presentación visual más limpia.