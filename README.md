# 🎯 Entrenador de Objeciones · CDI

Herramienta interactiva de entrenamiento en manejo de objeciones para el equipo comercial del **Círculo de Importadores (CDI)**.

Convierte el banco de 65 objeciones (General · Setter · Closer) en una app web con dos modos:

- **📚 Biblioteca** — Busca por palabra clave, filtra por rol y categoría (Dinero, Confianza, Técnica, Tiempo, Programa, Agencia, Competencia, Socio) y copia cada guion estratégico.
- **🎯 Entrenamiento (roleplay)** — El prospecto lanza la objeción, tú respondes en voz alta, revelas el guion CDI y te autoevalúas ("La dominé" / "Repasar"). Incluye barra de progreso y resumen de sesión.

## 🚀 Cómo usar

Es un solo archivo (`index.html`), sin dependencias.

- **Localmente:** abre `index.html` con doble clic en cualquier navegador.
- **Publicarlo gratis con GitHub Pages:**
  1. Sube esta carpeta a un repositorio de GitHub.
  2. Ve a **Settings → Pages**.
  3. En *Source* elige la rama `main` y carpeta `/root`.
  4. Guarda. En 1–2 minutos tendrás una URL pública para compartir con el equipo.

## ⌨️ Atajos (modo Entrenamiento)

- `Barra espaciadora` → Revelar respuesta
- `1` → La dominé
- `2` → Repasar

## 🔄 Actualizar el contenido

El contenido de las objeciones está dentro de `index.html` (arreglo `DATA` en el `<script>`). Para agregar o editar objeciones, modifica ese arreglo siguiendo el formato:

```js
{r:'Closer', c:'Dinero', o:'La objeción del prospecto', a:'La respuesta / guion estratégico'}
```

- `r` = rol (`General` | `Setter` | `Closer`)
- `c` = categoría
- `o` = objeción
- `a` = respuesta

---

Uso interno del equipo comercial · CDI
