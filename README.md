# 🌦️ MeteoRiotuerto

**Repositorio de datos meteorológicos históricos de una estación automática situada en Barrio de Arriba, Riotuerto (Cantabria, España).**

Este proyecto almacena, procesa y visualiza los registros climáticos recogidos ininterrumpidamente, ofreciendo recursos tanto para aficionados a la meteorología como para estudios climáticos locales.

> 🌐 **Sitio web oficial y almanaque interactivo:**  
> Acceda a la aplicación web del proyecto en **[https://egofer.github.io/meteoriotuerto-web/](https://egofer.github.io/meteoriotuerto-web/)** para explorar almanaques anuales, gráficos interactivos de alta resolución, comparativas históricas multianuales, efemérides y el cuaderno agroclimático de Riotuerto.

---

## 📍 Ubicación y geografía

La estación se encuentra en una ubicación geográfica particular que define su microclima:

* **Coordenadas:** [43.340920, -3.669827](https://www.openstreetmap.org/#map=14/43.34090/-3.67020&layers=VN) (WGS84 Lat Lon)
* **Altitud:** 115 msnm
* **Localidad:** Barrio de Arriba, Riotuerto (Cantabria, España).

Situada en el **valle del río Covadal** (afluente del Miera), la estación se ubica en las estribaciones de la Cordillera Cantábrica, a 16 km del aeropuerto de Santander, 14 km de la costa y 5 km del puerto de Alisas.

### Particularidades climáticas
1.  **Efecto orográfico:** La orientación noroeste del valle facilita la entrada de aire húmedo desde el mar Cantábrico, incrementando las precipitaciones.
2.  **Efecto Foehn (suradas):** La zona es propensa a vientos del sur que, tras ascender la cordillera y descargar su humedad, descienden hacia el valle secos y cálidos. Esto provoca aumentos bruscos de temperatura y descensos notables de la humedad relativa.

| Localización | Topografía del valle |
| :---: | :---: |
| ![Localización de la estación meteorológica](2024/img/location.png) | ![Topografía del valle](2024/img/topography.jpeg)|

---

## ⚙️ Ficha técnica de la estación

* **Hardware:** Sainlogic WS3500.
* **Conectividad:** Puerta de enlace Ecowitt GW1200.
* **Instalación:** Mástil de 3 metros sin obstáculos circundantes.
* **Inicio de registros:** 29 de noviembre de 2020.
* **Zona horaria:** UTC+1 (Horario peninsular español).

### Variables monitorizadas
La estación recopila datos cada 30 minutos de los siguientes parámetros:
* 🌡️ **Temperatura:** Exterior, sensación térmica y punto de rocío.
* 💧 **Humedad:** Relativa exterior.
* 💨 **Viento:** Velocidad media, dirección y ráfagas (rachas).
* ☔ **Precipitación:** Tasa de lluvia (intensidad) y acumulado diario.
* hPa **Presión atmosférica:** Relativa y absoluta.
* ☀️ **Radiación:** Radiación solar e índice UV.
* ...

---

## 📂 Estructura del repositorio

Los datos están organizados por años (`/2022`, `/2023`, `/2024`, `/2025`, `/2026`, `/2027`). Dentro de cada año, encontrarás la siguiente estructura:

### 📄 Datos (`/data`)
Formatos CSV estandarizados (separador decimal: punto).

* **`riotuerto_YYYY_30min.csv`**: El registro completo con alta resolución (cada 30 min). Ideal para análisis detallados.
* **`riotuerto_YYYY_diario.csv`**: Resumen climatológico con una fila por día (máximas, mínimas, acumulados).

### 📊 Gráficos (`/img`)
Visualizaciones generadas a partir de los datos anuales. A continuación se muestra una **galería de ejemplo correspondiente al año 2025**:

#### Temperatura y precipitaciones
| Climograma | Amplitud térmica |
| :---: | :---: |
| ![Climograma](2025/img/climogram_2025.png) | ![Rango de temperaturas](2025/img/temperature_range_2025.png) |

**Calendario de lluvia y temperatura media:**
![Calendario meteorológico](2025/img/rainfall_avg_temp_calendar_2025.png)

#### Análisis de viento
| Dirección y velocidad (radar) | Distribución de dirección |
| :---: | :---: |
| ![Radar de viento](2025/img/wind_direction_speed_2025.png) | ![Distribución de dirección](2025/img/wind_distribution_direction_2025.png) |

| Rachas máximas | Escala de Beaufort |
| :---: | :---: |
| ![Rachas máximas](2025/img/maximum_wind_speed_2025.png) | ![Escala de Beaufort](2025/img/wind_distribution_beaufort_scale_2025.png) |

---

## ⚖️ Licencia y uso
Estos datos se comparten con fines divulgativos y científicos. Si utilizas este dataset, se agradece la atribución al proyecto **MeteoRiotuerto**.
