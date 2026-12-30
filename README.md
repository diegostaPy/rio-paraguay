# FloodCast Paraguay — sitio GitHub Pages

Sitio estático (sin Jekyll): `index.html` carga primero el dashboard interactivo (`dashboard.html`) con botones superiores; el reporte está en `report.html`.

## Publicar

1. Crear un repositorio nuevo en GitHub (por ejemplo `floodcast-paraguay`).
2. En esta carpeta:

```powershell
git remote add origin https://github.com/<usuario>/floodcast-paraguay.git
git push -u origin main
```

3. En GitHub: Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
4. La página queda en `https://<usuario>.github.io/floodcast-paraguay/`, el dashboard en `https://<usuario>.github.io/floodcast-paraguay/dashboard.html` y el reporte en `https://<usuario>.github.io/floodcast-paraguay/report.html`.

> Modelo preliminar de investigación; debe ser validado antes de cualquier uso operativo. No reemplaza avisos oficiales de la DMH/DINAC.
