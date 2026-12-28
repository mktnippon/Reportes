# Dashboard NIPPON – Promoción de pastillas de freno

## Publicar en GitHub Pages
1. Crear un repositorio nuevo en GitHub.
2. Subir `index.html` a la raíz del repositorio.
3. Ir a Settings → Pages.
4. En Build and deployment, elegir Deploy from a branch.
5. Seleccionar `main` y `/ (root)`, guardar.
6. Abrir la URL que genera GitHub Pages.

## Actualización de datos
El dashboard incluye cifras iniciales. Para actualizar los KPI principales:
- Subir un Excel (.xlsx) o CSV (.csv) con dos columnas: `Indicador` y `Valor`.
- Indicadores reconocidos: `Conversaciones iniciadas`, `Consultas comerciales`, `Servicios concretados`, `Facturación`.
- También admite JSON con pares clave/valor, por ejemplo:
  {"Conversaciones iniciadas":118,"Consultas comerciales":70,"Servicios concretados":2,"Facturación":133875}

Nota: la importación actual actualiza los KPI principales y recalcula conversión. Los demás gráficos y tablas son datos fijos de la primera versión y deben editarse en `index.html` o ampliarse en una siguiente versión. PDF y Word se pueden seleccionar, pero no actualizan cifras automáticamente; se recomienda Excel/CSV estructurado.

## Logos
Los logos proporcionados por NIPPON están en `assets/` y se muestran en el encabezado y pie de página.
