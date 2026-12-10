# Análisis Censo 2022 (Argentina / Catamarca)

Dashboard web interactivo para visualizar los datos del **Censo Nacional de Población, Hogares y Viviendas 2022 (INDEC)** a partir de la planilla `datos_censo_2022.xlsx`.

El proyecto presenta indicadores, gráficos y tablas comparativas con foco en Argentina y la provincia de Catamarca.

## Demo / visualización

- **Archivo principal:** [`index.html`](./index.html)
- Para verlo localmente: abrir `index.html` en un navegador web.
- Para publicarlo en Vercel: importar este repositorio en [vercel.com/new](https://vercel.com/new) (framework: *Other*, sin comando de build; directorio de salida: raíz).

> Nota: la página carga Chart.js desde CDN, por lo que se recomienda conexión a internet para ver los gráficos. Los datos del censo están embebidos dentro del HTML.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `index.html` | Dashboard web interactivo (gráficos + tableros). |
| `datos_censo_2022.xlsx` | Fuente de datos original (planilla con las hojas del censo usadas en el dashboard). |
| `README.md` | Documentación del proyecto e historial de cambios. |

## Qué incluye el dashboard

El dashboard está organizado en 6 secciones (pestañas):

### 1. Resumen
- KPIs: población y hogares (Argentina y Catamarca, 2022).
- Comparación de población y hogares.
- Participación de Catamarca en el total nacional (%).
- Evolución histórica de la población nacional (censos 1869–2022).
- Crecimiento intercensal en personas.

### 2. Provincias
- Ranking Top 15 de provincias por población (2022).
- Crecimiento poblacional 2010–2022 (%) por provincia.
- Gráfico de burbujas: superficie (km²) vs. densidad (hab/km²), tamaño según población (opción para incluir/excluir CABA).
- Tabla completa de provincias (población 2010/2022, crecimiento, mujeres/varones, superficie, densidad).

### 3. Servicios y cocina
- Mapa de calor de acceso a servicios por provincia (% de hogares): agua de red, cloaca, gas de red para cocinar, internet y computadora/tablet.
- Combustible principal para cocinar por provincia (gráfico apilado %, con selector por región).
- Dispersión densidad vs. acceso a internet por provincia (opción incluir/excluir CABA).

### 4. Catamarca
- Radar comparativo Catamarca vs. total del país (indicadores de hogares/salud/sexo).
- Tabla comparativa con brecha (Catamarca - Argentina) en puntos porcentuales.
- Población por departamento de Catamarca (2010 vs. 2022).
- Variación 2010–2022 por departamento (%).
- Tabla detallada por departamento.

### 5. Demografía
- Pirámide de población de Argentina (2022) por grupos de edad y sexo registrado al nacer.
- Evolución de la población de 65 años y más (%) — Argentina vs. Catamarca (1970–2022).

### 6. Educación y salud
- Máximo nivel educativo alcanzado (Argentina, 2022), completo e incompleto.
- Recorrido educativo (embudo): etapa alcanzada por la población de 5+ años que ya no asiste.
- Cobertura de salud (selector Argentina/Catamarca).
- Población por sexo registrado al nacer (selector Argentina/Catamarca).

## Fuente de datos

- **INDEC** — Censo Nacional de Población, Hogares y Viviendas 2022. Resultados definitivos.  
  https://censo.gob.ar/index.php/datos_definitivos/
- **Serie histórica (censos 1869–2022):** DGEC Entre Ríos.  
  https://www.entrerios.gov.ar/dgec/censos-historicos/

Los datos utilizados se encuentran en `datos_censo_2022.xlsx` (hojas: Totales, Provincias, Cocina, Servicios, Catamarca vs país, Densidad e internet, Censos 1869-2022, Mayores de 65, Salud y sexo, Educación, Nivel educativo, Edades, Deptos Catamarca).

## Tecnologías utilizadas

- **HTML5 + CSS3** (diseño responsive, sin frameworks de build).
- **JavaScript** (vanilla) para procesamiento de datos y renderizado.
- **[Chart.js 4.4.1](https://www.chartjs.org/)** (CDN) para gráficos interactivos.

## Estructura / ejecución local

No requiere instalación ni build.

```bash
# opción 1: abrir directamente
# doble clic en index.html

# opción 2 (opcional): servir localmente
# python -m http.server 8000
# luego abrir http://localhost:8000
```

## Despliegue en Vercel

### Opción A — Desde la web (recomendada)
1. Subir este repositorio a GitHub (si aún no está actualizado en remoto).
2. Ir a https://vercel.com/new e importar el repositorio.
3. Configuración: Framework Preset = **Other**, Build Command = *(vacío)*, Output Directory = *(vacío/raíz)*.
4. Deploy.

### Opción B — Con Vercel CLI
```bash
npm i -g vercel   # o usar npx vercel
cd analisiscenso
vercel --prod
```

## Historial de cambios / modificaciones

| Fecha | Cambio | Detalle |
|---|---|---|
| 2026-05-20 | Inicialización del repositorio | Commit inicial (`573562e`) con `README.md`. |
| 2026-05-20 | Creación del dashboard | Se generó `index.html` con dashboard interactivo (6 secciones, múltiples gráficos y tablas) a partir de `datos_censo_2022.xlsx`. |
| 2026-05-20 | Incorporación de fuente de datos | Se agregó `datos_censo_2022.xlsx` al repositorio como referencia de la fuente utilizada. |
| 2026-05-20 | Actualización de documentación | Se actualizó `README.md` con descripción del proyecto, estructura, secciones del dashboard, fuentes, instrucciones de uso/despliegue e historial de cambios. |

## Autoría / contexto

Proyecto realizado para análisis y visualización de datos del Censo 2022 (Argentina/Catamarca) en el marco de actividades de IA Generativa / análisis de datos.

---

_Si se agregan nuevas visualizaciones, filtros o fuentes, actualizar este README y la tabla de historial de cambios._
