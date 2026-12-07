# Altura Cowork — Simulacro Riwi

Landing page para **Altura Cowork**, desarrollada como parte del simulacro de Riwi utilizando HTML5 y Tailwind CSS.

## Tecnologías utilizadas

- **HTML5**: estructura semántica de la página (`index.html`).
- **Tailwind CSS v4** (vía CDN `@tailwindcss/browser@4`): estilos, diseño responsivo y paleta de colores oscuros (`#0F1720`, `#1A2535`, `#131D2A`, acento `#FFB347`).

## Avance actual

### 1. Esqueleto base y encabezado (`<header>`)
- Configuración inicial del documento `index.html` con idioma en español (`es`) y carga de Tailwind CSS v4.
- Barra de navegación con la marca **Altura cowork** y enlaces a las secciones: **Inicio**, **Nosotros**, **Espacios**, **Preguntas**, **Opiniones** y **Precios** (con diseño adaptable para pantallas medianas y grandes).

### 2. Sección Inicio (`#Inicio`)
- Encabezado principal: *"Espacios que impulsan tu forma de trabajar"*.
- Descripción de la propuesta de valor (escritorios, oficinas y salas listas para equipos).
- Campo de entrada para correo electrónico y botón **"Reservar visita"**.

### 3. Sección Nosotros (`#nosotros`)
- Diseño en cuadrícula de dos columnas (`md:grid-cols-2`) con texto e imagen.
- Presentación de **Altura Cowork** y sus tres sedes en **El Poblado, Laureles y Envigado** (internet de fibra, café de origen y comunidad).
- Botón de llamada a la acción **"Ver Espacios"** apuntando a `#espacios`.

### 4. Pie de página (`<footer>`)
- Estructura base del `<footer>` creada con fondo `#131D2A`, pendiente de contenido.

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

- [ ] Desarrollar la sección **Espacios** (`#espacios`).
- [ ] Desarrollar la sección **Preguntas**.
- [ ] Desarrollar la sección **Opiniones**.
- [ ] Desarrollar la sección **Precios**.
- [ ] Completar el contenido del `<footer>`.
- [ ] Actualizar el título del documento (`<title>`) y enlazar todas las anclas del menú de navegación.
