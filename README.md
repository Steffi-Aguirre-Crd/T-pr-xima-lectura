# 📚 Tu Próxima Lectura

Aplicación interactiva hecha en un notebook de Python para organizar tu biblioteca personal y decidir **qué leer después**.

> Es una versión **manual**: no usa inteligencia artificial y trabaja solo con los libros que tú escribes. Todo se guarda en un archivo local.

## ¿Qué puedes hacer?
| Sección | Descripción |
|---|---|
| 📖 **Mi biblioteca** | Libros con estado: pendiente, leyendo, leído o por conseguir. Búsqueda y filtros por género, vibra, extensión y estado |
| 🛒 **Por conseguir** | Lista de deseos que no entra en los sorteos hasta que pulses «¡Ya lo tengo!» |
| ⭐ **Leídos y reseñas** | Estrellas, medidores de 0 a 5 (misterio, romance, humor, tensión…) y mini reseña |
| 🎰 **Ruleta literaria** | Elige al azar entre tus pendientes, con filtros opcionales |
| 🔮 **Oráculo del lector** | Tres preguntas (vibra, extensión y género) y puntúa cada libro: 5 puntos por vibra, 4 por género, 3 por extensión |
| ⚔️ **Duelo 1 vs 1** | Torneo por eliminación entre tus pendientes hasta quedar un campeón |
| 🙈 **Cita a ciegas** | Títulos ocultos: eliges solo por género, vibra y extensión |
| 🎨 **Temas** | Claro, Negro, Azul y Moradito |

## Cómo ejecutarlo

**Opción A — Google Colab (sin instalar nada)**
1. Entra a [colab.research.google.com](https://colab.research.google.com) → *Archivo → Subir cuaderno* → elige `Tu_proxima_lectura.ipynb`.
2. *Entorno de ejecución → Ejecutar todo*. La app aparece al final del notebook.

**Opción B — En tu computador**
```bash
pip install -r requirements.txt
jupyter notebook Tu_proxima_lectura.ipynb
```
Luego *Run → Run All Cells* y baja hasta la última celda.

## Datos
- Tu lista se guarda en `tbr_lecturas.json` y el tema elegido en `tbr_ajustes.json`, en la misma carpeta del notebook. Esos archivos **no se suben a GitHub** (están en `.gitignore`) porque son tu biblioteca personal.
- Si el archivo no existe, la app arranca con 6 libros de ejemplo.
- Las tipografías (Fraunces y Plus Jakarta Sans) se cargan desde Google Fonts. Sin internet la app funciona igual, con una tipografía del sistema.

## Estructura del notebook
Importaciones → datos iniciales → cargar y guardar → estilos (CSS con variables por tema) → componentes reutilizables → estado y avisos → una celda por sección → navegación y app completa.

## Herramientas
Python · ipywidgets · Jupyter

## Autora
**Steffi Johana Aguirre Cardona** — [@Steffi-Aguirre-Crd](https://github.com/Steffi-Aguirre-Crd)
