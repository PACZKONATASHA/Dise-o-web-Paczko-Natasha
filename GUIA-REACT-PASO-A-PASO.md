# Guía Completa: Tu Proyecto HTML Convertido a React

## Índice
1. [¿Qué es React?](#1-qué-es-react)
2. [¿Por qué Vite?](#2-por-qué-vite)
3. [Estructura del Proyecto](#3-estructura-del-proyecto)
4. [Archivos de Configuración](#4-archivos-de-configuración)
5. [El Punto de Entrada](#5-el-punto-de-entrada)
6. [Entendiendo los Componentes](#6-entendiendo-los-componentes)
7. [useState - Manejo de Estado](#7-usestate---manejo-de-estado)
8. [useEffect - Efectos Secundarios](#8-useeffect---efectos-secundarios)
9. [JSX vs HTML](#9-jsx-vs-html)
10. [Cómo Correr el Proyecto](#10-cómo-correr-el-proyecto)

---

## 1. ¿Qué es React?

React es una **librería de JavaScript** creada por Facebook para construir interfaces de usuario.

### Diferencia Principal con HTML Tradicional:

**HTML Tradicional:**
- Un solo archivo `index.html` con TODO el contenido
- JavaScript separado que manipula el DOM directamente
- Cuando algo cambia, hay que buscar el elemento y modificarlo manualmente

**React:**
- La página se divide en **componentes** (piezas reutilizables)
- Cada componente es como un "bloque de LEGO" que tiene su propia lógica
- Cuando algo cambia, React actualiza automáticamente solo lo necesario

### Analogía Simple:
Imagina que tu página web es una casa:
- **HTML tradicional**: La casa es una sola pieza de concreto
- **React**: La casa está hecha de bloques modulares (cocina, baño, habitación). Podés cambiar un bloque sin tocar los demás.

---

## 2. ¿Por qué Vite?

**Vite** es una herramienta que nos ayuda a:

1. **Compilar el código**: React usa una sintaxis especial (JSX) que los navegadores no entienden. Vite lo convierte a JavaScript normal.

2. **Servidor de desarrollo**: Cuando guardás un archivo, automáticamente recarga la página.

3. **Optimización**: Cuando publicás tu sitio, Vite lo comprime y optimiza.

### Comandos de Vite:

```bash
npm run dev      # Inicia el servidor de desarrollo (http://localhost:5173)
npm run build    # Compila para producción (crea carpeta /dist)
npm run preview  # Previsualiza la versión de producción
```

---

## 3. Estructura del Proyecto

```
eje/
├── index.html          # Página HTML principal (muy simple)
├── package.json        # Lista de dependencias y scripts
├── vite.config.js      # Configuración de Vite
├── node_modules/       # Librerías instaladas (NO TOCAR)
├── public/
│   └── img/            # Imágenes estáticas (accesibles directamente)
└── src/
    ├── main.jsx        # Punto de entrada de React
    ├── App.jsx         # Componente principal con toda la lógica
    └── App.css         # Estilos (mismo CSS que tenías antes)
```

### ¿Por qué esta estructura?

- **public/**: Todo lo que pongas acá se sirve directamente. Las imágenes van acá porque no necesitan procesamiento.
- **src/**: Código fuente que Vite procesa y compila.
- **node_modules/**: Librerías de terceros. Se genera automáticamente con `npm install`.

---

## 4. Archivos de Configuración

### 4.1 package.json

```json
{
  "name": "natasha-paczko-web",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.1",
    "vite": "^5.0.0"
  }
}
```

**Explicación:**
- `scripts`: Comandos que podés ejecutar con `npm run [nombre]`
- `dependencies`: Librerías necesarias para que funcione (React)
- `devDependencies`: Librerías solo para desarrollo (Vite)

### 4.2 vite.config.js

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

**Explicación:**
- Le dice a Vite que use el plugin de React para compilar archivos JSX

### 4.3 index.html

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/png" href="/img/logo-natasha.png" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Diseño de Webs Simples y Modernas | Natasha Paczko</title>
    <!-- Fuentes de Google -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond..." rel="stylesheet">
  </head>
  <body>
    <div id="root"></div>  <!-- ACÁ SE MONTA TODA LA APP -->
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

**Explicación:**
- El `<div id="root">` es un contenedor vacío
- React va a "inyectar" toda la aplicación dentro de ese div
- El script carga el archivo `main.jsx` que inicia todo

---

## 5. El Punto de Entrada

### src/main.jsx

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './App.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

**Línea por línea:**

1. `import React from 'react'` → Importa la librería React
2. `import ReactDOM from 'react-dom/client'` → Importa el renderizador para el navegador
3. `import App from './App.jsx'` → Importa el componente principal
4. `import './App.css'` → Importa los estilos CSS

5. `ReactDOM.createRoot(document.getElementById('root'))` → Busca el div con id="root"
6. `.render(<App />)` → Renderiza el componente App dentro de ese div
7. `<React.StrictMode>` → Modo estricto que ayuda a detectar errores (opcional)

---

## 6. Entendiendo los Componentes

### ¿Qué es un Componente?

Un componente es una **función de JavaScript que retorna HTML** (en realidad JSX).

### Ejemplo Simple:

```jsx
// Esto es un componente
function Saludo() {
  return <h1>Hola Mundo</h1>
}
```

### Cómo se usa:

```jsx
// En otro lugar del código
<Saludo />
```

Esto renderiza: `<h1>Hola Mundo</h1>`

### Tu Header como Componente:

**ANTES (HTML tradicional):**
```html
<header class="nav">
  <a class="brand" href="#">
    <img class="brandLogo" src="./img/logo-natasha.png" alt="Natasha Paczko">
  </a>
  <nav class="menuDesktop">
    <a href="#que-hago">Qué hago</a>
    ...
  </nav>
</header>
```

**AHORA (React):**
```jsx
function Header() {
  return (
    <header className="nav">
      <a className="brand" href="#">
        <img className="brandLogo" src="/img/logo-natasha.png" alt="Natasha Paczko" />
      </a>
      <nav className="menuDesktop">
        <a href="#que-hago">Qué hago</a>
        ...
      </nav>
    </header>
  )
}
```

### Diferencias Clave:

| HTML | React (JSX) |
|------|-------------|
| `class="algo"` | `className="algo"` |
| `<img src="...">` | `<img src="..." />` (se cierra) |
| `for="input"` | `htmlFor="input"` |
| `onclick="funcion()"` | `onClick={funcion}` |

---

## 7. useState - Manejo de Estado

### ¿Qué es el Estado?

El **estado** son datos que pueden cambiar y cuando cambian, React actualiza la pantalla automáticamente.

### Ejemplo: Menú Hamburguesa

**ANTES (JavaScript tradicional):**
```javascript
const btn = document.getElementById("menuBtn");
const menu = document.getElementById("menuMobile");

btn.addEventListener("click", () => {
  menu.classList.toggle("open");  // Modificás el DOM directamente
});
```

**AHORA (React con useState):**
```jsx
import { useState } from 'react'

function Header() {
  // useState retorna: [valor actual, función para cambiar el valor]
  const [menuOpen, setMenuOpen] = useState(false)  // false = estado inicial

  const toggleMenu = () => {
    setMenuOpen(!menuOpen)  // Cambia true/false
  }

  return (
    <header>
      <button onClick={toggleMenu}>☰</button>
      
      {/* La clase cambia automáticamente según el estado */}
      <nav className={`menuMobile ${menuOpen ? 'open' : ''}`}>
        ...
      </nav>
    </header>
  )
}
```

### ¿Cómo funciona?

1. `useState(false)` → Crea una variable de estado con valor inicial `false`
2. Retorna un array: `[menuOpen, setMenuOpen]`
   - `menuOpen` → El valor actual (true o false)
   - `setMenuOpen` → Función para cambiar el valor
3. Cuando llamás `setMenuOpen(!menuOpen)`, React:
   - Cambia el valor de `menuOpen`
   - Vuelve a renderizar el componente con el nuevo valor
   - La clase CSS se actualiza automáticamente

### Ejemplo: Formulario de Contacto

```jsx
function Contacto() {
  // Un estado para cada campo del formulario
  const [formData, setFormData] = useState({
    nombre: '',
    tipo: '',
    mensaje: ''
  })

  // Función que se ejecuta cuando escribís en un input
  const handleChange = (e) => {
    const { id, value } = e.target  // Obtiene el id y valor del input
    setFormData(prev => ({
      ...prev,           // Mantiene los valores anteriores
      [id]: value        // Actualiza solo el campo que cambió
    }))
  }

  return (
    <form>
      <input 
        id="nombre" 
        value={formData.nombre}      // El valor viene del estado
        onChange={handleChange}       // Cuando cambia, actualiza el estado
      />
    </form>
  )
}
```

---

## 8. useEffect - Efectos Secundarios

### ¿Qué son los Efectos?

Los efectos son acciones que ocurren **después** de que el componente se renderiza.

Ejemplos:
- Agregar event listeners
- Hacer peticiones a APIs
- Modificar el título de la página

### Ejemplo: Cerrar Menú con Escape

**ANTES (JavaScript tradicional):**
```javascript
document.addEventListener("keydown", (e) => {
  if (e.key === "Escape") closeMenu();
});
```

**AHORA (React con useEffect):**
```jsx
import { useState, useEffect } from 'react'

function Header() {
  const [menuOpen, setMenuOpen] = useState(false)

  const closeMenu = () => setMenuOpen(false)

  // useEffect se ejecuta después del render
  useEffect(() => {
    const handleEscape = (e) => {
      if (e.key === 'Escape') closeMenu()
    }
    
    // Agrega el event listener
    document.addEventListener('keydown', handleEscape)
    
    // Función de limpieza (se ejecuta cuando el componente se desmonta)
    return () => {
      document.removeEventListener('keydown', handleEscape)
    }
  }, [])  // [] = solo se ejecuta una vez al montar el componente

  return (...)
}
```

### Anatomía de useEffect:

```jsx
useEffect(() => {
  // 1. CÓDIGO QUE SE EJECUTA
  // Esto corre después de cada render (o según las dependencias)
  
  return () => {
    // 2. FUNCIÓN DE LIMPIEZA (opcional)
    // Esto corre antes de que el efecto se ejecute de nuevo
    // o cuando el componente se desmonta
  }
}, [dependencias])  // 3. ARRAY DE DEPENDENCIAS
```

### Array de Dependencias:

| Dependencias | Comportamiento |
|--------------|----------------|
| `[]` (vacío) | Se ejecuta solo UNA vez al montar |
| `[menuOpen]` | Se ejecuta cada vez que `menuOpen` cambia |
| Sin array | Se ejecuta en CADA render (peligroso) |

---

## 9. JSX vs HTML

JSX es una extensión de JavaScript que permite escribir HTML dentro de JavaScript.

### Reglas de JSX:

#### 1. Usar `className` en vez de `class`
```jsx
// Mal ❌
<div class="container">

// Bien ✅
<div className="container">
```

#### 2. Todas las etiquetas deben cerrarse
```jsx
// Mal ❌
<img src="foto.jpg">
<input type="text">
<br>

// Bien ✅
<img src="foto.jpg" />
<input type="text" />
<br />
```

#### 3. Expresiones JavaScript van entre llaves `{}`
```jsx
const nombre = "Natasha"
const edad = 25

return (
  <div>
    <p>Hola {nombre}</p>           {/* Variables */}
    <p>Edad: {edad}</p>
    <p>Año: {2024 + 1}</p>          {/* Expresiones */}
    <p className={edad > 18 ? 'adulto' : 'menor'}>  {/* Condicionales */}
  </div>
)
```

#### 4. Estilos inline son objetos
```jsx
// HTML tradicional
<h3 style="margin: 0; color: red;">

// JSX
<h3 style={{ margin: 0, color: 'red' }}>
// Nota: dobles llaves {{ }} - una para JSX, otra para el objeto
```

#### 5. Eventos en camelCase
```jsx
// HTML
<button onclick="handleClick()">

// JSX
<button onClick={handleClick}>     // Sin paréntesis
<button onClick={() => handleClick()}>  // Con función flecha si necesita parámetros
```

#### 6. Retornar UN solo elemento raíz
```jsx
// Mal ❌
return (
  <h1>Título</h1>
  <p>Párrafo</p>
)

// Bien ✅ - Envuelto en un div
return (
  <div>
    <h1>Título</h1>
    <p>Párrafo</p>
  </div>
)

// Bien ✅ - Usando Fragment (no agrega HTML extra)
return (
  <>
    <h1>Título</h1>
    <p>Párrafo</p>
  </>
)
```

---

## 10. Cómo Correr el Proyecto

### Instalación (solo la primera vez):

```bash
cd c:\Users\matia\OneDrive\Escritorio\curso-educaction-it\ejercio-1\eje
npm install
```

### Desarrollo:

```bash
npm run dev
```

Abrí http://localhost:5173 en tu navegador.

**Cuando guardás cambios**, la página se recarga automáticamente.

### Producción:

```bash
npm run build
```

Esto crea una carpeta `dist/` con archivos optimizados para subir a un servidor.

---

## Resumen: De HTML a React

### Lo que cambió:

| Antes (HTML) | Ahora (React) |
|--------------|---------------|
| 1 archivo `index.html` grande | Muchos componentes pequeños |
| JavaScript separado | Lógica dentro de cada componente |
| Manipulación directa del DOM | useState actualiza automáticamente |
| Event listeners manuales | Props como `onClick`, `onChange` |
| `class` | `className` |
| Etiquetas no cerradas | Todas las etiquetas se cierran |

### Lo que NO cambió:
- El CSS es exactamente el mismo
- Las imágenes son las mismas
- La estructura visual es idéntica
- El resultado final se ve igual

---

## Componentes de tu Proyecto

| Componente | Descripción |
|------------|-------------|
| `Header` | Navegación con menú hamburguesa |
| `Hero` | Banner principal con foto y cita |
| `QueHago` | Sección "Qué hago" |
| `PorQueWeb` | Sección con 4 tarjetas de razones |
| `ComoTrabajo` | Sección con 3 cards de proceso |
| `ProcessCard` | Card individual del proceso (reutilizable) |
| `Diferencial` | Sección diferencial |
| `ParaQuien` | Sección "Para quién" |
| `TrabajoDestacado` | Sección del proyecto destacado |
| `Contacto` | Formulario de contacto |
| `Footer` | Pie de página |
| `App` | Componente principal que une todo |

---

## Próximos Pasos para Aprender Más

1. **Documentación oficial de React**: https://react.dev
2. **Tutorial interactivo**: https://react.dev/learn
3. **Vite**: https://vitejs.dev

---

*Documento generado el 25/02/2026*
*Proyecto: Natasha Paczko Web - Versión React*
