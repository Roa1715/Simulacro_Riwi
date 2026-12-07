# Altura Cowork — Simulacro Riwi

Landing page para **Altura Cowork**, desarrollada como parte del simulacro de Riwi utilizando HTML5 y Tailwind CSS.

## Tecnologías utilizadas

- **HTML5**: estructura semántica de la página (`index.html`).
- **Tailwind CSS v4** (vía CDN `@tailwindcss/browser@4`): estilos, diseño responsivo y paleta de colores oscuros (`#0F1720`, `#1A2535`, `#131D2A`, acento `#FFB347`).
- **CSS3 (`@keyframes`)**: animación continua para el carrusel automático de testimonios sin JavaScript.

## Avance actual

### 1. Esqueleto base y encabezado (`<header>`)
- Configuración inicial del documento `index.html` con idioma en español (`es`) y carga de Tailwind CSS v4.
- Barra de navegación responsiva con la marca **Altura cowork** y enlaces a todas las secciones (**Inicio**, **Nosotros**, **Espacios**, **Preguntas**, **Opiniones** y **Precios**), con desplazamiento horizontal sin barra visible en pantallas pequeñas (`overflow-x-auto`) y efecto `hover` al color acento (`#FFB347`).

### 2. Sección Inicio (`#Inicio`)
- Encabezado principal: *"Espacios que impulsan tu forma de trabajar"*.
- Descripción de la propuesta de valor (escritorios, oficinas y salas listas para equipos).
- Campo de entrada para correo electrónico y botón **"Reservar visita"** con bordes redondeados y dimensiones definidas (`w-60`, `w-40`, `p-2`).

### 3. Sección Nosotros (`#nosotros`)
- Diseño en cuadrícula de dos columnas (`md:grid-cols-2`) con texto e imagen.
- Presentación de **Altura Cowork** y sus tres sedes en **El Poblado, Laureles y Envigado** (internet de fibra, café de origen y comunidad).
- Botón de llamada a la acción **"Ver Espacios"** apuntando a `#espacios`.

### 4. Sección Espacios (`#Espacios`)
- Diseño en cuadrícula de dos columnas (`md:grid-cols-2`).
- Encabezado *"Planes para cada etapa de tu equipo"* y descripción dirigida a freelancers, startups y equipos remotos.
- Tarjetas informativas (`#1A2535`) con los tipos de espacios disponibles:
  - **Escritorio Flexible**: acceso a cualquier puesto libre.
  - **Oficina privada**: espacio cerrado para equipos, con llave y mobiliario incluido.
  - **Salas de reunión**: reserva por horas con pantalla y videollamada listas.

### 5. Sección Preguntas (`#preguntas`)
- Diseño en cuadrícula de dos columnas (`md:grid-cols-2`).
- Columna de **Preguntas frecuentes** con respuestas sobre visitas de prueba, beneficios de la membresía y cambio de plan.
- Columna de suscripción al boletín (*"¿Quieres conocer Altura"*) con campo de correo electrónico y botón **"Suscribirme"**.

### 6. Sección Opiniones (`#opiniones`)
- Encabezado *"Lo que dice nuestra comunidad"*.
- Carrusel horizontal continuo y automático hecho solo con CSS (`@keyframes carrusel`, sin JavaScript) que se pausa al pasar el cursor o seleccionar una tarjeta (`:hover` / `:focus-within`).
- Testimonios de la comunidad (**Laura Mejía**, **Andrés Cardona** y **Sofía Rendón**) en tarjetas con fondo `#1A2535` por defecto y cambio a `#FFB347` con texto oscuro (`#0F1720`) al pasar el cursor o seleccionarlas.

### 7. Pie de página (`<footer>`) y `<aside>`
- Bloque `<aside>` reservado antes del pie de página para contenido complementario.
- Pie de página con fondo `#131D2A`, aviso de derechos de autor (*"© 2026 Altura Cowork. Todos los derechos reservados."*) y enlaces de navegación rápida (**Opiniones**, **Precios**, **Nosotros**, **Espacios** y **Volver arriba**) con efecto `hover` a blanco.

## Estructura del proyecto

```text
.
├── index.html
└── README.md
```

## Cómo visualizar el proyecto

1. Clona o descarga el repositorio:
   ```bash
   git clone https://github.com/Roa1715/Simulacro_Riwi.git
   ```
2. Abre el archivo `index.html` directamente en tu navegador web (o con una extensión como Live Server).

## Próximos pasos

- [ ] Desarrollar la sección **Precios** (`#precios`).
- [ ] Completar o definir el contenido del bloque `<aside>`.
- [ ] Sincronizar los testimonios del segundo bloque del carrusel en `#opiniones` (todavía conserva textos/nombres de ejemplo en dos tarjetas).
- [ ] Actualizar el título del documento (`<title>`) y uniformar mayúsculas/minúsculas en los `id` de secciones (`#Inicio`/`#inicio`, `#Espacios`/`#espacios`).
