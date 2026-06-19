# 🌸 Plant Quiz

Un juego de trivia de plantas directamente en el navegador, sin dependencias ni servidor. Disponible en español e inglés.

## Cómo jugar

Abre `plant_quiz.html` en cualquier navegador moderno. No requiere instalación ni conexión a un servidor propio, pero sí necesita acceso a Internet para cargar las imágenes de las plantas desde Unsplash.

1. Elige el idioma (🇪🇸 Español / 🇬🇧 English).
2. Pulsa **Empezar** y trata de identificar cada planta a partir de su foto.
3. Cada ronda tiene **15 preguntas** con **3 opciones** de respuesta.
4. Tienes **3 vidas** y **12 segundos** por pregunta. Si se acaba el tiempo, pierdes una vida.
5. Al terminar, guarda tu nombre para aparecer en el ranking local.

## Puntuación

| Resultado | Porcentaje | Descripción |
|---|---|---|
| Semillita | 0–39 % | ¡Con práctica florecerás! |
| Brote joven | 40–59 % | ¡Ya creces hacia la luz! |
| Jardín en flor | 60–74 % | Tienes talento para la botánica |
| Árbol sabio | 75–89 % | ¡Enhorabuena! |
| Reina del jardín | 90–100 % | ¡Dominas todas las plantas! |

## Características

- **56 plantas** en la base de datos (flores, árboles, hierbas, plantas de interior…)
- Imágenes servidas desde Unsplash CDN con múltiples fotos por planta para mayor variedad
- Ranking persistente en `localStorage` (sin servidor)
- Bilingüe: español e inglés
- Sin dependencias externas (solo la fuente Nunito de Google Fonts)

## Estructura

El proyecto es un único archivo autocontenido:

```
plant_quiz.html   ← todo el juego: HTML + CSS + JavaScript
```

## Tecnologías

- HTML5 / CSS3 (animaciones, variables CSS)
- JavaScript vanilla
- Imágenes: [Unsplash](https://unsplash.com) (CDN público)
- Fuente: [Nunito](https://fonts.google.com/specimen/Nunito) (Google Fonts)
