# La Plantería - Jardín-Vivero y Talleres Artesanales

Sitio web estático para plantería con talleres de café, velas aromáticas y jabones artesanales.

## Estructura

```
/
├── index.html          # Página principal
├── styles.css          # Estilos globales
├── vercel.json         # Configuración Vercel
├── README.md
└── talleres/
    ├── jabones/
    │   └── index.html  # /talleres/jabones
    ├── cafe/
    │   └── index.html  # /talleres/cafe
    └── velas-aromaticas/
        └── index.html  # /talleres/velas-aromaticas
```

## Desplegar en Vercel (gratis)

### Opción 1: Con GitHub

1. Crea un repositorio en GitHub y sube este proyecto
2. Ve a [vercel.com](https://vercel.com) e inicia sesión
3. Click en "Add New" → "Project"
4. Importa tu repositorio de GitHub
5. Vercel detectará automáticamente el proyecto estático
6. Click en "Deploy" — ¡listo!

### Opción 2: Con Vercel CLI

1. Instala Vercel CLI: `npm i -g vercel`
2. En la carpeta del proyecto: `vercel`
3. Sigue las instrucciones (login si es necesario)
4. Tu sitio estará en una URL como `ballalte.vercel.app`

## Agregar imágenes

Cuando tengas las fotos, colócalas en una carpeta `images/` y actualiza los HTML:

```html
<img src="/images/hero.jpg" alt="Descripción">
```

Reemplaza los divs con clase `*-placeholder` por etiquetas `<img>`.
