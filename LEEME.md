# Matemáticas Activas — sitio (carpeta única de origen)

Actualizado: 14/10/2026. Esta carpeta es el sitio completo: todo se edita **acá** y nada se copia a mano desde otras carpetas.

## Qué se sube a la web (GitHub Pages → matematicasactivas.com)
Todo el contenido de esta carpeta **excepto** `backend/` y `_revisar/` (ya están en `.gitignore`).
⚠️ No borrar ni olvidar `CNAME`: es lo que conecta el dominio.

| Carpeta / archivo | Qué es |
|---|---|
| `index.html`, `styles.css`, `scripts.js`, `supabase-config.js` | Portada, estilos y lógica principal |
| `nav.js`, `nav.css` | Menú con desplegables (Herramientas y cuenta) + ajustes para celular |
| `planes.js`, `planes.css` | Los 4 planes y el armador del Plan a Medida |
| `materias/` | Las 8 páginas de materia. `materias/Juegos/mas/` = 4 juegos traídos de Reino |
| `calculadora/` | Calculadora Inteligente **protegida** (ver abajo) + 86 páginas de temas en `calculadora/temas/` |
| `pizarra/` | Pizarra virtual (traída de Reino de las Matemáticas) |
| `docentes/` | Portal para docentes. `mi-curso.html` = panel de progreso por curso. `recursos/` = planificaciones (Word), planilla de seguimiento (Excel) y hoja milimetrada |
| `calculadora.js` | Generador de ejercicios que usan las páginas de Álgebra y Aritmética (no borrar) |
| `sitemap.xml`, `robots.txt` | Para Google: 105 páginas, incluidos los 86 temas |
| `google55b9045f49693ba8.html` | Verificación de Google Search Console (no borrar) |

## Calculadora Inteligente — versión protegida (restaurada el 14/10/2026)
- La copia que se había unido el 13/10 traía los 7 motores públicos. Se reemplazó por la versión protegida que está en GitHub.
- En `calculadora/js/` solo deben estar: `app.min.js`, `cuenta.js`, `cuenta-usuario.js`, `motor-aritmetica.js`, `trabajador.js`.
  **Si ves `motor-algebra.js` u otro motor ahí, NO lo subas.**
- Aritmética: pública y gratis, sin cuenta. Álgebra, geometría, trigonometría, cálculo, integrales y estadística:
  3 por día con cuenta gratis (se resuelven en el servidor); ilimitada con Premium, Plan a Medida (Calculadora) o calculadora 7 días.
- `cuenta-usuario.js` + `css/cuenta.css`: botón "Inicio" y botón "Ingresar" (misma cuenta que la página principal o cuenta nueva
  creada desde la calculadora). Usa la misma conexión que `cuenta.js`.
- `sw.js` (versión `mpp-ma-20261014b`): si cambiás archivos de la calculadora, subí el número de versión para que los navegadores
  no muestren la versión vieja guardada.
- La versión sin proteger quedó en `_revisar/calculadora-SIN-PROTEGER-no-subir/` (no subir nunca).

## Planes
- Gratis $0 · Básico $8.000 (23 días) · Premium $16.000 (30 días, con Calculadora ilimitada) · Plan a Medida desde $2.000 (30 días).
- Plan a Medida: Calculadora $6.000, Pizarra $5.000, Juegos $2.000, cada materia $3.000; 10% de descuento con 3–4 opciones, 20% con 5+.
- Si cambiás un precio: `planes.js` (lo que se ve) **y** `backend/supabase/functions/crear-preferencia` + `webhook-mercadopago` (lo que se cobra).
- Solo el admin sube archivos (panel de admin: menú de la cuenta → "Panel de admin", o `index.html#admin`).

## backend/ (no se publica) — único lugar del código del servidor
- `backend/supabase/functions/`: crear-preferencia, webhook-mercadopago, entregar-motores, resolver-calculadora.
- `backend/supabase/migrations/`: **todas aplicadas el 14/10/2026** (A, plan_a_medida, solo_admin_sube) con `backend/APLICAR-EN-SUPABASE.sql`.
  (`2026-10-13_B_tabla_accesos_BORRADOR.sql` quedó reemplazada por el Plan a Medida: no aplicar.)
- Funciones `crear-preferencia` (v9) y `webhook-mercadopago` (v8) publicadas el 14/10/2026.
- Web publicada en GitHub (motedit/matematicas-activa, rama main) el 14/10/2026.

## Mi curso (14/10/2026)
- Tablas `cursos` y `progreso` en Supabase: `backend/APLICAR-MI-CURSO-EN-SUPABASE.sql`.
- La calculadora envía el progreso cuando el alumno tiene un código de curso (enlace `calculadora/?curso=CODIGO`).
- `calculadora/datos/plataforma.js`: herramientas docentes activadas, conexión de progreso y enlaces "Ver la clase de este tema" (`clases.porTema`).

## Pendientes conocidos
- Pizarra: modo prueba sin compra (sin guardar ni descargar). Juegos: abiertos (decisión del 14/10/2026).
- Probar en vivo con una cuenta gratis, una Premium y una con Plan a Medida.
- Los motores viejos siguen en el historial de commits de GitHub (repo público).

## _revisar/ (no se publica)
Respaldos de cada cambio (`respaldo-2026-10-1x-…`), documentos internos (`documentos/`) y archivos viejos (`viejos/`).
Fuera de esta carpeta, en `Pagina/_para_borrar/`, quedaron las copias viejas (Calculadora sin proteger, Juegos y Pizarra de Reino,
carpetas de vista previa): se pueden borrar cuando confirmes que todo anda.
