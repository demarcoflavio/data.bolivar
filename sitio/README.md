# Presupuesto Abierto Bolívar · Data Bolívar

Sitio estático (HTML + CSS + JSON, sin build). Muestra el presupuesto **2026** (Ordenanza 3142) y el **proyecto 2027**.

## Ver en local (VS Code)
Abrí la carpeta en VS Code y usá **Go Live** (extensión Live Server). Con doble clic en `index.html` no carga los datos.

## Publicar (GitHub + Vercel)
1. Subí el contenido de esta carpeta a un repositorio de GitHub (`index.html` en la raíz).
2. En Vercel: *Add New → Project → Import* del repositorio. Framework: **Other**, sin comando de build, directorio de salida vacío.

## Estructura
- `index.html` · lógica de las páginas (inicio con cuadrante 2026 | 2027, explorar, temas, comparar, fuentes)
- `style.css` · colores y tipografía en `:root` (`--y2026` y `--y2027` colorean cada ejercicio)
- `data/presupuesto.json` · cifras 2026 · `data/presupuesto-2027.json` · cifras 2027 · `data/textos.json` · menú y textos
- `pdfs/2027/` · los 22 anexos originales del proyecto 2027 (se abren desde "Fuentes")

## Cuando el HCD apruebe el presupuesto 2027
En `data/presupuesto-2027.json`, dentro de `ejercicio`: cambiá `condicion` (por ejemplo «Aprobado por Ordenanza N.º … · fecha») y `fuentePrincipal` (etiqueta, texto y url de la ordenanza). Si los montos cambian en el HCD, hay que volver a generar las partidas.

## Enlaces
`#/2026/…` y `#/2027/…` indican el ejercicio. Los enlaces viejos sin año (`#/partida/ID`) siguen abriendo 2026.
