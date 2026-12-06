# Simulador de Presupuesto

Aplicación web sencilla para simular un presupuesto personal: registra **ingresos** y **gastos**, calcula el **saldo** y muestra un **historial** que se conserva en el navegador con `localStorage`.

**Demo en GitHub Pages:** https://barajasdev.github.io/simuladorPresupuesto/

## Funcionalidades

- Registro de movimientos (descripción, monto y tipo).
- Tarjetas de resumen: total de ingresos, total de gastos y saldo (en rojo si es negativo).
- Historial con filtro (Todos / Ingresos / Gastos), eliminación individual y borrado total.
- Validación del formulario con mensajes en pantalla, sin `alert()`.
- Persistencia de datos: el historial sigue ahí al recargar o cerrar el navegador.
- Diseño responsivo (una sola columna en pantallas pequeñas).

## Cómo ejecutarlo

No requiere instalación ni dependencias.

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/BarajasDev/simuladorPresupuesto.git
   ```
2. Abrir `index.html` con doble clic en cualquier navegador (o con la extensión *Live Server* de VS Code).
3. O bien, abrir directamente la versión publicada en GitHub Pages.

## Ubicación de cada tema en el código

Todo el proyecto está en `index.html`. Cada tema está marcado con un comentario `[TEMA N]` para localizarlo rápido (Ctrl+F).

| # | Tema | Dónde está | Qué hace |
|---|------|-----------|----------|
| 1 | Variables en `:root` | `<style>`, bloque `:root { ... }` | Define colores, espacios, radio y sombra una sola vez; se usan con `var(--nombre)` en todo el CSS. |
| 2 | Flexbox | `.encabezado`, `form`, `.filtros`, `.lista`, `.movimiento` | Alinea elementos en una dimensión: título/fecha, campos del formulario en columna, botones de filtro y cada fila del historial. |
| 3 | CSS Grid | `.resumen` y `.contenido` | Acomoda en dos dimensiones: 3 tarjetas de resumen en columnas iguales y el layout formulario (1fr) + historial (2fr). |
| 4 | `.map()` / `.filter()` / `.reduce()` | `calcularTotales()`, `renderizarHistorial()` y evento de eliminar | `.filter()` separa ingresos/gastos y aplica el filtro; `.reduce()` suma los montos; `.map()` convierte cada movimiento en un `<li>`. |
| 5 | Validación sin `alert()` | `validarFormulario()`, `mostrarError()`, `limpiarError()` | Muestra el error debajo de cada campo con borde rojo y lo quita cuando el usuario corrige. |
| 6 | `localStorage` con JSON | `cargarMovimientos()`, `guardarMovimientos()` | Guarda el arreglo con `JSON.stringify` y lo recupera con `JSON.parse` bajo la clave `simulador_presupuesto_movimientos`. |

## Tecnologías

HTML5, CSS3 y JavaScript (vanilla), sin librerías externas.

## Autor

Jahaziel Barajas Avila — Ingeniería en Desarrollo de Software, 08IDESVA — CESUN.
