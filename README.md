# KORE System — Página de presentación

Landing de **KORE System**, una aplicación web para administrar las ventas, la caja, las deudas y las citas de un negocio, con un asistente de inteligencia artificial.
Está hecha con **HTML y CSS** (sin librerías).

## Cómo abrirla

1. Abre XAMPP y presiona **Start** en **Apache**.
2. Entra a <http://localhost/kore-system/>.

## Las demos

La sección **Pruébalo con una demo** tiene dos negocios de ejemplo. Cada botón abre su inicio de sesión en otra pestaña:

| Demo | Carpeta | Usuario / contraseña |
|---|---|---|
| Barbería Sami's | `../nuevo-proyecto/` | Barberia / Barberia123 |
| Clínica Dental Sonríe | `../demo-dentista/` | Dentista / Dentista123 |

Las tres carpetas tienen que estar juntas dentro de `htdocs`, porque los botones usan esas direcciones.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página |
| `estilos.css` | Colores (índigo de KORE System) y diseño. Se carga con `?v=6`: si lo cambias, sube el número |
| `imagenes/logo.png` | Logo de KORE System |
| `imagenes/capturas/` | Capturas de las dos demos (sección "Así se ve") |
| `imagenes/demos/` | Logos de la barbería y del consultorio (tarjetas de la demo) |
| `.htaccess` | Le pide al navegador que no use copias viejas |
