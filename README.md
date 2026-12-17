# Curriculum Vitae Interactivo y Responsive

Este proyecto consiste en un **Currículum Vitae web** desarrollado con HTML5 y CSS3. La idea principal fue crear una página que no solo mostrara información personal y académica, sino que también tuviera un diseño limpio, profesional, responsivo y con algunos elementos interactivos.

El CV incluye información sobre mi formación en Ingeniería en Computación, habilidades técnicas, proyectos desarrollados y áreas de interés, principalmente **desarrollo de software e Inteligencia Artificial**.

---

## 1. Estructura del proyecto

El proyecto está dividido de una forma sencilla para mantener separados el contenido, los estilos y las imágenes.

```text
CV/
├── index.html
├── CSS/
│   └── styles.css
├── img/
│   └── FOTO.png
└── README.md
```

- `index.html`: contiene toda la estructura y contenido del currículum.
- `CSS/styles.css`: contiene los estilos, animaciones, modo oscuro y diseño responsivo.
- `img/FOTO.png`: fotografía utilizada en el encabezado.
- `README.md`: documentación del proyecto.

---

## 2. Estructura HTML5

Para organizar el currículum se utilizaron etiquetas semánticas de HTML5. Esto permite que el código sea más fácil de leer y que cada parte tenga una función clara.

### 2.1 Configuración inicial

El documento comienza con la configuración básica de HTML5:

```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Currículum Vitae de Raziel Morales Pérez">

    <title>CV - Raziel Morales Pérez</title>

    <link rel="stylesheet" href="CSS/styles.css">
</head>
```

La etiqueta `viewport` es importante porque permite que la página se adapte correctamente a pantallas de diferentes tamaños, principalmente tabletas y teléfonos.

También se enlaza el archivo CSS desde la carpeta `CSS`.

---

### 2.2 Contenedor principal

Todo el contenido se encuentra dentro de un contenedor principal:

```html
<div class="cv-container">
    ...
</div>
```

Este contenedor permite controlar el ancho máximo del currículum, el fondo, los bordes, las sombras y el espacio interno.

---

## 3. Encabezado del perfil

La primera parte visible de la página es el encabezado. Aquí se muestra la fotografía, nombre, carrera, una pequeña descripción y algunos accesos rápidos.

```html
<header class="profile-header">

    <div class="avatar-wrapper">
        <img
            src="./img/FOTO.png"
            alt="Fotografía de Raziel Morales Pérez"
            class="profile-avatar">
    </div>

    <div class="profile-title">

        <p class="profile-label">Curriculum Vitae</p>

        <h1>Raziel Morales Pérez</h1>

        <h2>Ingeniería en Computación</h2>

        <p class="tagline">
            Estudiante de Ingeniería en Computación enfocado en desarrollo
            de software e IA, programación y construcción de soluciones tecnológicas.
        </p>

    </div>

</header>
```

La fotografía se carga de forma local desde la carpeta `img`.

El encabezado utiliza `Flexbox`, por lo que en una computadora la fotografía aparece junto a la información, mientras que en dispositivos más pequeños se acomoda de manera vertical.

---

## 4. Fotografía de perfil

Para la fotografía se utilizó un recorte ovalado. La imagen mantiene sus proporciones gracias a `object-fit: cover`.

```css
.profile-avatar {
    display: block;
    width: 165px;
    height: 195px;
    object-fit: cover;
    object-position: center 25%;
    border: 4px solid var(--card-bg);
    border-radius: 50%;
    outline: 2px solid var(--accent-color);
    box-shadow: var(--shadow-avatar);
}
```

El `border-radius: 50%` combinado con un ancho y alto diferentes genera la forma ovalada.

También se agregó un efecto al pasar el cursor:

```css
.profile-avatar:hover {
    transform: translateY(-4px) scale(1.035);
    outline-color: var(--accent-hover);
    box-shadow: 0 16px 35px rgba(2, 132, 199, 0.30);
}
```

El objetivo del efecto es que sea visible pero sin exagerarlo, ya que se busca mantener un diseño profesional.

---

## 5. Datos rápidos

Debajo de la descripción principal se agregaron pequeños botones o *badges* para mostrar información de forma rápida.

```html
<div class="header-badges">

    <span class="pill-badge">
        Oaxaca, México
    </span>

    <a
        href="https://github.com"
        target="_blank"
        rel="noopener noreferrer"
        class="pill-badge pill-link">
        GitHub
    </a>

    <a
        href="mailto:correo@ejemplo.com"
        class="pill-badge pill-link">
        Correo
    </a>

</div>
```

Los íconos se colocaron utilizando SVG directamente dentro del HTML. De esta manera no fue necesario utilizar una librería externa de íconos.

En CSS se utilizó `inline-flex` para alinear correctamente el ícono y el texto:

```css
.pill-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.4rem 0.8rem;
    border: 1px solid var(--border-color);
    border-radius: 30px;
}
```

---

## 6. Botones de acción

Se agregaron dos botones principales:

- **Exportar PDF**
- **Contactar**

```html
<div class="action-buttons">

    <button
        type="button"
        onclick="window.print()"
        class="btn btn-primary">
        Exportar PDF
    </button>

    <a href="#contacto" class="btn btn-secondary">
        Contactar
    </a>

</div>
```

El botón **Exportar PDF** utiliza:

```javascript
window.print()
```

Esto abre la ventana de impresión del navegador, desde donde también se puede guardar el currículum como PDF.

El botón **Contactar** utiliza un enlace interno hacia el pie de página:

```html
<a href="#contacto">Contactar</a>
```

Como el documento tiene:

```css
html {
    scroll-behavior: smooth;
}
```

el desplazamiento hacia la sección de contacto se realiza de forma suave.

---

## 7. Perfil profesional

La sección de perfil profesional resume mi formación y el área en la que quiero continuar desarrollándome.

```html
<section class="cv-section about-section">

    <h3 class="section-title">Perfil Profesional</h3>

    <p>
        Estudiante de Ingeniería en Computación con formación en programación,
        algoritmos, estructuras de datos y desarrollo de software. Interesado en
        el diseño de soluciones tecnológicas eficientes y bien estructuradas,
        aplicando pensamiento analítico y buenas prácticas de desarrollo.
        Tengo especial interés en el área de Inteligencia Artificial, en la cual
        busco especializarme y desarrollar experiencia en el uso de modelos,
        análisis de datos y técnicas de aprendizaje automático para la solución
        de problemas reales.
    </p>

</section>
```

Además de describir conocimientos actuales, el texto deja claro mi interés por continuar mi formación en **Inteligencia Artificial, aprendizaje automático y análisis de datos**.

---

## 8. Educación académica

Para mostrar la formación académica se utilizó una tarjeta independiente.

```html
<section class="cv-section">

    <h3 class="section-title">Educación Académica</h3>

    <div class="education-card">

        <div class="edu-header">

            <div>
                <h4>Ingeniería en Computación</h4>

                <p class="institution">
                    Universidad Tecnológica de la Mixteca
                </p>
            </div>

            <span class="edu-date">
                En curso · Quinto semestre concluido
            </span>

        </div>

        <p class="edu-details">
            Terminé el quinto semestre de Ingeniería en Computación en la UTM.
            Durante estos semestres he trabajado con programación, estructuras de datos,
            algoritmos, bases de datos, desarrollo web, ingeniería de software y compiladores,
            así como diseño digital y arquitectura de computadoras.
            Me gusta llevar lo que aprendo a proyectos y seguir explorando el desarrollo
            de software y la inteligencia artificial.
            En los próximos semestres cursaré materias como sistemas operativos y redes de computadoras.
        </p>

    </div>

</section>
```

La tarjeta utiliza un borde azul en el lado izquierdo para diferenciarla visualmente del resto de la página.

```css
.education-card {
    padding: 1.4rem;
    background: var(--surface-soft);
    border: 1px solid var(--border-color);
    border-left: 4px solid var(--accent-color);
    border-radius: 12px;
}
```

También tiene un pequeño efecto al pasar el cursor.

---

## 9. Habilidades técnicas

Las habilidades se muestran mediante etiquetas para que puedan identificarse rápidamente.

```html
<div class="skills-grid">

    <span class="skill-badge">Python</span>
    <span class="skill-badge">C / C++</span>
    <span class="skill-badge">Java</span>
    <span class="skill-badge">JavaScript</span>
    <span class="skill-badge">HTML5</span>
    <span class="skill-badge">CSS3</span>
    <span class="skill-badge">SQL</span>
    <span class="skill-badge">Ensamblador x86-64</span>
    <span class="skill-badge">Git</span>
    <span class="skill-badge">GitHub</span>
    <span class="skill-badge">Linux</span>
    <span class="skill-badge">PostgreSQL</span>
    <span class="skill-badge">Docker</span>

</div>
```

En lugar de utilizar una cuadrícula fija, las habilidades usan `Flexbox` con `flex-wrap`.

```css
.skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 0.7rem;
}
```

Esto permite que las etiquetas se acomoden automáticamente dependiendo del espacio disponible.

Los badges también tienen un efecto al pasar el cursor:

```css
.skill-badge:hover {
    color: #ffffff;
    background: var(--accent-color);
    border-color: var(--accent-color);
    transform: translateY(-3px);
    box-shadow: 0 7px 16px rgba(2, 132, 199, 0.20);
}
```

---

## 10. Proyectos destacados

La sección de proyectos muestra algunos trabajos realizados durante mi formación.

Cada proyecto utiliza un elemento `<article>`, ya que cada tarjeta puede considerarse un contenido independiente.

### Proyecto 1: Analizador Léxico

```html
<article class="project-card">

    <span class="project-number">01</span>

    <h4>Analizador Léxico</h4>

    <p class="project-tech">
        Python • Autómatas • Git • GitHub
    </p>

    <p>
        Desarrollo de un analizador léxico basado en un autómata
        finito determinista para reconocer tokens, operadores,
        identificadores, literales y otros elementos de un lenguaje.
    </p>

</article>
```

Este proyecto está relacionado con compiladores y el uso de autómatas finitos deterministas para reconocer elementos de un lenguaje.

---

### Proyecto 2: Optimización de Algoritmos de Ordenamiento

```html
<article class="project-card">

    <span class="project-number">02</span>

    <h4>Optimización de Algoritmos de Ordenamiento</h4>

    <p class="project-tech">
        C • Ensamblador x86-64 • Algoritmos • GitHub
    </p>

    <p>
        Comparación de rendimiento entre implementaciones en C y
        ensamblador de algoritmos de ordenamiento como burbuja,
        burbuja mejorado y selección, analizando su eficiencia
        mediante distintas versiones de cada algoritmo.
    </p>

    <a
        href="https://github.com/razmorales/assembly-sorting"
        target="_blank"
        rel="noopener noreferrer"
        class="project-link">
        Ver proyecto en GitHub →
    </a>

</article>
```

En este caso también se agregó un enlace al repositorio del proyecto.

```css
.project-link {
    display: inline-block;
    margin-top: 1rem;
    color: var(--accent-color);
    font-size: 0.82rem;
    font-weight: 700;
    text-decoration: none;
    transition: var(--transition-smooth);
}

.project-link:hover {
    color: var(--accent-hover);
    transform: translateX(4px);
}
```

---

### Proyecto 3: Optimización de Operaciones Matriciales

```html
<article class="project-card">

    <span class="project-number">03</span>

    <h4>Optimización de Operaciones Matriciales</h4>

    <p class="project-tech">
        C • Ensamblador x86-64 • SIMD • Álgebra Lineal
    </p>

    <p>
        Implementación y optimización de operaciones matriciales
        como transpuesta, multiplicación, determinante e inversa.
        Se desarrollaron versiones en C y ensamblador utilizando
        instrucciones vectoriales para comparar tiempos de ejecución,
        ciclos de procesador y aceleración.
    </p>

</article>
```

Este proyecto muestra el uso de programación de bajo nivel y operaciones vectoriales para analizar el rendimiento de distintas implementaciones.

---

### Proyecto 4: Aplicación Web Responsiva

```html
<article class="project-card">

    <span class="project-number">04</span>

    <h4>Aplicación Web Responsiva</h4>

    <p class="project-tech">
        HTML5 • CSS3 • JavaScript
    </p>

    <p>
        Desarrollo de una interfaz web adaptable para computadoras,
        tabletas y dispositivos móviles utilizando diseño responsivo
        y organización semántica del contenido.
    </p>

</article>
```

Este mismo currículum funciona como ejemplo del uso de HTML5, CSS3, diseño adaptable e interacción básica en una página web.

---

## 11. Diseño de las tarjetas de proyectos

Los proyectos se organizan con CSS Grid:

```css
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.25rem;
    margin-top: 0.5rem;
}
```

La combinación de `auto-fit` y `minmax()` permite crear automáticamente el número de columnas que caben en la pantalla.

En pantallas grandes se pueden mostrar varias tarjetas por fila, mientras que en una pantalla pequeña se acomodan en una sola columna.

Cada tarjeta también tiene una línea superior animada:

```css
.project-card::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 3px;
    background: linear-gradient(
        90deg,
        var(--accent-color),
        var(--accent-hover)
    );
    transform: scaleX(0);
    transform-origin: left;
    transition: transform var(--transition-smooth);
}

.project-card:hover::before {
    transform: scaleX(1);
}
```

---

## 12. Variables CSS

Para no repetir los mismos colores y valores muchas veces se utilizaron variables globales dentro de `:root`.

```css
:root {
    --primary-color: #172033;
    --accent-color: #0284c7;
    --accent-hover: #0369a1;
    --background-color: #eef2f7;
    --card-bg: #ffffff;
    --surface-soft: #f8fafc;
    --text-primary: #172033;
    --text-secondary: #64748b;
    --border-color: #e2e8f0;
    --shadow-soft: 0 10px 30px rgba(15, 23, 42, 0.07);
    --shadow-card: 0 12px 30px rgba(15, 23, 42, 0.10);
    --shadow-avatar: 0 10px 30px rgba(2, 132, 199, 0.20);
    --transition-smooth: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

Por ejemplo:

```css
color: var(--accent-color);
```

permite reutilizar el mismo azul en títulos, bordes, botones y enlaces.

Si posteriormente se quisiera cambiar la paleta de colores, solo sería necesario modificar las variables.

---

## 13. Modo oscuro automático

El CV puede cambiar de colores automáticamente dependiendo de la configuración del sistema operativo o navegador.

```css
@media (prefers-color-scheme: dark) {
    :root {
        --primary-color: #f1f5f9;
        --accent-color: #38bdf8;
        --accent-hover: #7dd3fc;
        --background-color: #0b1120;
        --card-bg: #0f172a;
        --surface-soft: #182235;
        --text-primary: #f1f5f9;
        --text-secondary: #94a3b8;
        --border-color: #263449;
    }
}
```

Con `prefers-color-scheme: dark` no se necesita un botón adicional para cambiar entre modo claro y oscuro. El navegador utiliza la preferencia configurada por el usuario.

---

## 14. Efectos de interacción

Se agregaron efectos `:hover` en diferentes elementos:

- Fotografía.
- Botones.
- Badges de contacto.
- Habilidades.
- Tarjeta de educación.
- Tarjetas de proyectos.
- Enlace hacia GitHub.

Un ejemplo es el efecto de las tarjetas:

```css
.project-card:hover {
    transform: translateY(-6px);
    border-color: rgba(2, 132, 199, 0.35);
    box-shadow: var(--shadow-card);
}
```

El desplazamiento es pequeño para que la página se sienta interactiva pero siga conservando un estilo sencillo.

---

## 15. Animación de entrada

Al cargar la página, el contenedor principal aparece con un pequeño desplazamiento vertical.

```css
@keyframes fadeInUp {
    from {
        opacity: 0;
        transform: translateY(25px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}
```

La animación se aplica de esta forma:

```css
.cv-container {
    animation: fadeInUp 0.75s cubic-bezier(0.16, 1, 0.3, 1);
}
```

También se agregó soporte para usuarios que tienen activada la opción de reducir movimiento:

```css
@media (prefers-reduced-motion: reduce) {
    * {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}
```

---

## 16. Diseño responsivo

El currículum fue pensado para verse correctamente en computadora, tableta y teléfono.

Se utilizaron dos puntos principales de cambio:

- `768px` para tabletas.
- `480px` para teléfonos.

### Tabletas

```css
@media (max-width: 768px) {
    .profile-header {
        flex-direction: column;
        gap: 1.5rem;
        text-align: center;
    }

    .profile-avatar {
        width: 145px;
        height: 175px;
    }

    .header-badges,
    .action-buttons {
        justify-content: center;
    }
}
```

Cuando la pantalla es más pequeña, la fotografía deja de aparecer al lado del texto y pasa a colocarse arriba.

---

### Teléfonos

```css
@media (max-width: 480px) {
    .cv-container {
        padding: 1.5rem 1.15rem;
        border: none;
        border-radius: 0;
        box-shadow: none;
    }

    .profile-avatar {
        width: 130px;
        height: 160px;
    }

    .action-buttons {
        flex-direction: column;
    }

    .btn {
        width: 100%;
    }

    .projects-grid {
        grid-template-columns: 1fr;
    }
}
```

En teléfonos se aprovecha prácticamente todo el ancho de la pantalla y las tarjetas de proyectos pasan a mostrarse una debajo de otra.

---

## 17. Estilos para impresión y PDF

Como se trata de un currículum, también se agregaron estilos especiales para impresión.

```css
@media print {
    body {
        padding: 0;
        background: #ffffff;
        color: #111827;
    }

    .cv-container {
        max-width: 100%;
        padding: 0;
        border: none;
        border-radius: 0;
        box-shadow: none;
        animation: none;
    }

    .action-buttons {
        display: none;
    }
}
```

Cuando se imprime:

- Se cambia el fondo a blanco.
- Se eliminan sombras.
- Se eliminan animaciones.
- Se ocultan los botones que no son necesarios en el documento final.
- Se intenta evitar que las tarjetas se corten entre páginas.

```css
.project-card,
.education-card {
    break-inside: avoid;
}
```

---

## 18. Pie de página y contacto

La última sección contiene los datos principales de contacto.

```html
<footer class="cv-footer" id="contacto">

    <address class="contact-info">

        <div class="contact-item">
            <span>Correo</span>
            <a href="mailto:correo@ejemplo.com">
                correo@ejemplo.com
            </a>
        </div>

        <div class="contact-item">
            <span>Teléfono</span>
            <a href="tel:+520000000000">
                +52 000 000 0000
            </a>
        </div>

        <div class="contact-item">
            <span>GitHub</span>

            <a
                href="https://github.com"
                target="_blank"
                rel="noopener noreferrer">
                github.com/usuario
            </a>
        </div>

    </address>

    <p class="copyright">
        © 2026 Raziel Morales Pérez
    </p>

</footer>
```

La etiqueta `<address>` se utilizó porque esta sección contiene información de contacto.

---

## 19. Tecnologías utilizadas

Para realizar este proyecto se utilizaron principalmente:

- **HTML5** para la estructura del currículum.
- **CSS3** para diseño, colores, responsividad y animaciones.
- **Flexbox** para distribuir elementos del encabezado, habilidades y contacto.
- **CSS Grid** para organizar los proyectos.
- **Media Queries** para adaptar el diseño a distintos dispositivos.
- **SVG** para los íconos.
- **JavaScript básico** únicamente mediante `window.print()` para abrir la opción de impresión y exportación a PDF.

No se utilizaron frameworks ni librerías externas para el diseño.

---

## 20. Características principales

El resultado final incluye:

- Diseño limpio y profesional.
- Fotografía ovalada.
- Perfil profesional.
- Información académica.
- Habilidades técnicas.
- Proyectos destacados.
- Enlaces de contacto.
- Acceso directo a GitHub.
- Modo claro y oscuro automático.
- Animaciones y efectos `hover`.
- Diseño adaptable a computadora, tableta y teléfono.
- Botón para exportar o imprimir como PDF.
- Estilos específicos para impresión.

---

## 21. Ejecución del proyecto

No se necesita instalar ninguna dependencia.

Solo es necesario tener la estructura de carpetas correcta y abrir el archivo:

```text
index.html
```

en cualquier navegador moderno.

También se puede abrir desde Visual Studio Code utilizando una extensión como **Live Server**, aunque no es obligatorio.

---

## 22. Conclusión

Con este proyecto busqué crear un currículum diferente a un documento tradicional, utilizando conocimientos de desarrollo web para presentar mi información de una manera más visual e interactiva.

Además de mostrar mi perfil académico, habilidades y proyectos, el CV permite aplicar conceptos de HTML semántico, diseño responsivo, Flexbox, CSS Grid, animaciones, modo oscuro y estilos de impresión.

El resultado es una página sencilla de utilizar, adaptable a diferentes dispositivos y que se puede seguir actualizando conforme avance mi formación profesional y agregue nuevos proyectos.
