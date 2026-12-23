# Competencia · Piezas y Servicio — Grupo Autocentro PR

Dashboard interactivo de inteligencia competitiva para **Piezas y Servicio** de **Grupo Autocentro** en Puerto Rico. Monitorea ofertas vigentes en portales web, cupones de taller y anuncios activos en **Meta Ads Library** frente a concesionarios oficiales, dealers multimarca/de lujo y Quick Lubes / Auto Parts cercanos.

---

## Enlaces Directos por Marca (GitHub Pages)

* **Dashboard Maestro (Todas las marcas):** https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/
* **Nissan:** https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/nissan.html
* **Toyota:** https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/toyota.html
* **Chrysler:** https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/chrysler.html
* **Autocentro Más:** https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/autocentro-mas.html

---

## Cobertura del Monitoreo (40 Entidades)

Los **6 Quick Lubes y Auto Parts cercanos** (*Pep Boys PR, Advance Auto Parts PR, O'Reilly Auto Parts PR, Hi-Tech Auto Care, El Túnel Quick Lube y Meineke Car Care PR*) se muestran integrados dentro de cada marca para facilitar la comparación directa lado a lado.

| Marca | Entidades Monitoreadas | Enlace Directo |
|---|---|---|
| **Todas (Consolidado)** | 40 entidades únicas (sin duplicados) | [Abrir Maestro](https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/) |
| **Nissan** | Autocentro Nissan + 6 dealers Nissan + 6 Quick Lubes/Auto Parts (13) | [Abrir Nissan](https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/nissan.html) |
| **Toyota** | Autocentro Toyota + 7 dealers Toyota + 6 Quick Lubes/Auto Parts (14) | [Abrir Toyota](https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/toyota.html) |
| **Chrysler** | Autocentro Chrysler + 6 dealers CDJR/Mopar + 6 Quick Lubes/Auto Parts (13) | [Abrir Chrysler](https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/chrysler.html) |
| **Autocentro Más** | Autocentro Más + 4 dealers de lujo + 7 multimarca + 6 Quick Lubes/Auto Parts (18) | [Abrir Autocentro Más](https://axisautomotivelab.github.io/Dashboard-Competencia-Servicio/autocentro-mas.html) |

---

## Vistas Disponibles

1. **🏆 Resumen:** KPIs ejecutivos, gráficas comparativas por entidad y categoría, y tabla de posicionamiento (*Ventaja Autocentro*, *Paridad*, *Brecha / Atención*) con acciones recomendadas.
2. **📣 Ofertas en Meta:** Tarjetas de anuncios de servicio y piezas en Meta Ads Library con creativos/imágenes, precios gancho, copy literal, estado (*Activo* / *Terminó*) y enlace directo al anuncio.
3. **🌐 Ofertas en websites:** Tabla filtrable de cupones, precios y promociones vigentes en los portales oficiales con miniaturas, condiciones y enlace directo a la página de especiales.
4. **⚖️ Comparativo de precios:** Matriz lado a lado por entidad (*Aceite y Mantenimiento*, *Frenos y Gomas*, *Piezas y Baterías*, *Meta Ads* y *Portal*).
5. **🔔 Cambios:** Bitácora cronológica de cortes y variaciones detectadas frente a corridas anteriores.

Incluye filtros contextuales por **Entidad**, **Segmento**, **Categoría**, **Posición/Estado**, búsqueda libre y exportación directa a **CSV / Excel** (`⬇ Exportar a Excel`).

---

## Publicación en GitHub Pages

1. Sube todos los archivos de esta carpeta (`index.html`, `nissan.html`, `toyota.html`, `chrysler.html`, `autocentro-mas.html` y este `README.md`) a la raíz de la rama `main` de tu repositorio.
2. En GitHub, ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona **Source: Deploy from a branch**, rama **`main`** y carpeta **`/ (root)`**, luego haz clic en **Save**.
4. En 1–2 minutos el dashboard quedará publicado en:
   `https://<tu-usuario-o-org>.github.io/<nombre-del-repo>/`

---

## Actualización de Datos

Los archivos HTML son autocontenidos (sin dependencias de backend) y se regeneran automáticamente a partir de `datos_monitoreo_servicio.json` ejecutando:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "generar_monitoreo_servicio.ps1"
```

---

*Uso interno corporativo · Grupo Autocentro Puerto Rico.*
