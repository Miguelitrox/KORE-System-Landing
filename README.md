# KORE System — Página de presentación

Landing de **KORE System**, una aplicación web para administrar las ventas, la caja, las deudas y las citas de un negocio, con un asistente de inteligencia artificial.
Está hecha con **HTML y CSS** (sin librerías).

## Cómo abrirla

- **En internet:** <https://kore-system-one.vercel.app>. Vercel la publica sola cada vez que se sube un cambio a la rama `main` de este repositorio.
- **En tu computadora:** abre XAMPP, presiona **Start** en **Apache** y entra a <http://localhost/kore-system/>.

Vercel no usa el `.htaccess` (eso es de Apache), pero de todas formas le pide al navegador que revise si hay una versión nueva.
Los botones **Entrar a la demo** por ahora solo funcionan en la computadora: las demos usan PHP y MySQL, y Vercel no tiene eso.
Cuando las demos estén en un hosting con PHP, esos botones se cambian a sus direcciones de internet.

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
