# PROYECTO DE ANÁLISIS DE ACCIDENTES DE TRÁNSITO EN BOGOTÁ
# Predicción de Riesgos y Zonas Críticas mediante Machine Learning

## ESTRUCTURA DEL PROYECTO

Este proyecto analiza los accidentes de tránsito en Bogotá utilizando técnicas de 
Machine Learning y Explainable AI para identificar patrones, predecir gravedad y 
localizar zonas críticas.

---

## NOTEBOOKS DEL PROYECTO

### 1. DATA WRANGLING (data_wrangling/data_w.ipynb)
**Objetivo:** Limpieza y preparación del dataset original

**Transformaciones realizadas:**
- Carga del dataset desde archivo Excel
- Conversión de variables categóricas binarias (SI/Vacío → 1/0)
- Extracción de componentes temporales (año, mes, día) desde fecha
- Exportación del dataset limpio (clean_dataset.xlsx)

**Variables procesadas:**
- Con_Bicicleta, Con_Carga, Con_Embriaguez, Con_Huecos, Con_Menores, Con_Moto, 
  Con_Peaton, Con_Persona_Mayor, Con_Velocidad, Con_Rutas, Con_TPI, Con_TPP, 
  Con_SITP, Con_Troncal, Con_Alimentador, Con_Zonal, Con_Taxi, etc.

---

### 2. ANÁLISIS EXPLORATORIO (Exploratory Analysis/eda.ipynb)
**Objetivo:** Descubrir patrones, tendencias y factores de riesgo

**Análisis realizados:**

#### 3. Distribución de Gravedad
- Análisis de frecuencias (Solo Daños, Con Heridos, Con Muertos)
- Identificación de la categoría dominante
- Exportación: distribucion_gravedad.png

#### 4. Patrones Temporales por Hora
- Distribución horaria completa (0-23h)
- Identificación de horas pico
- Clasificación por franjas horarias (madrugada, mañana, tarde, noche)
- Análisis de gravedad según hora
- Exportación: accidentes_por_hora.png

#### 5. Concentración Temporal (Día × Hora)
- Heatmap cruzando día de la semana con hora del día
- Top 10 concentraciones críticas
- Comparación días laborales vs fin de semana
- Exportación: heatmap_temporal.png

#### 6. Factores de Riesgo
- Prevalencia de cada factor (Moto, Bicicleta, Velocidad, Embriaguez, Huecos)
- Ranking de factores más comunes
- Análisis de combinaciones múltiples
- Distribución por gravedad
- Exportación: factores_riesgo.png

#### 7. Distribución Geoespacial
- Top 10 localidades con mayor accidentalidad
- Análisis de concentración geográfica
- Scatter plot de coordenadas por gravedad
- Mapa de calor interactivo con Folium
- Exportaciones: accidentes_por_localidad.png, heatmap_accidentes_bogota.html

**Carpeta de exportación:** bogota-mobilityrisk-data-analysis/public/images/

---

### 3. MODELADO PREDICTIVO (models/models.ipynb)
**Objetivo:** Predecir gravedad y localizar zonas de alto riesgo

**Variable Objetivo:**
- Target_Gravedad: 0=Solo Daños, 1=Con Heridos, 2=Con Muertos

#### 4. Modelo de Clasificación (Random Forest)
**Configuración:**
- 200 estimadores, max_depth=10
- class_weight='balanced' (manejo de desbalanceo)
- División 70/30 entrenamiento/prueba
- Variables: Hora, Día, Localidad, Clase, factores de riesgo

**Métricas exportadas:**
- Matriz de confusión
- Importancia de variables (Feature Importance)
- Reporte de clasificación (precision, recall, f1-score)

#### 5. Clustering Geográfico (DBSCAN)
- Identificación de 4,090 clusters de accidentes
- eps=0.001 (≈100-150m), min_samples=10
- Caracterización de clusters por tipo de riesgo:
  * Riesgo Peatonal (Alta Letalidad)
  * Riesgo Motociclista
  * Riesgo Ciclistas
  * Otros/Mixto

#### 6. Explainable AI (SHAP)
**Análisis de interpretabilidad:**
- Valores SHAP para clase "Con Muertos"
- Identificación de factores que aumentan letalidad
- Comparativa: factores de lesiones vs mortalidad

**Visualizaciones SHAP:**
- Summary plot general
- Mapa de calor espacial (SHAP × Coordenadas)
- Mapa de calor temporal (Hora × Día)
- Impacto por localidad

#### 7. Caracterización de Clusters
- Top 10 clusters por densidad
- Ubicaciones específicas (direcciones y localidades)
- Mapas interactivos con marcadores
- Mapa integral con heatmap + clusters críticos
- Análisis automático de tipo de riesgo

#### 8. Exportación para Web
**Estructura creada:**
- web_exports/images/: Gráficos PNG (300 DPI)
- web_exports/maps/: Mapas HTML interactivos
- web_exports/data/: Archivos JSON con métricas

**Archivos exportados:**
- Imágenes: matriz_confusion.png, importancia_variables.png, shap_*.png, 
  heatmap_temporal.png, heatmap_localidad.png, distribucion_clusters.png, 
  perfil_top5_clusters.png
- Mapas: heatmap_shap_con_muertos.html, clusters_criticos.html, 
  Mapa_Preciso_Clusters_Bogota.html
- JSON: classification_report.json, top_10_clusters.json, feature_importances.json

---

## HALLAZGOS CLAVE

### Patrones Temporales:
- Horas pico de accidentalidad en horarios laborales (mañana y tarde)
- Días laborales concentran ~80% de los accidentes
- Mayor riesgo de accidentes fatales en madrugada

### Factores de Riesgo:
- Motocicletas: Factor más prevalente en accidentes
- Peatones: Factor con mayor letalidad (según SHAP)
- Velocidad y embriaguez: Contribuyentes significativos a gravedad

### Distribución Geográfica:
- Alta concentración en 5 localidades principales (~40% del total)
- 4,090 clusters identificados con distintos perfiles de riesgo
- Zonas peatonales con mayor riesgo de fatalidad

### Rendimiento del Modelo:
- Clasificación exitosa de gravedad de accidentes
- Identificación precisa de factores que aumentan letalidad
- Clusters geográficos coinciden con zonas conocidas de alta accidentalidad

---

## INTEGRACIÓN WEB

Los resultados de este análisis alimentan una aplicación web interactiva (React + Vite)
ubicada en: bogota-mobilityrisk-data-analysis/

**Componentes de la app:**
- Visualizaciones del EDA
- Resultados del modelo de clasificación
- Interpretabilidad con SHAP
- Mapas interactivos de clusters críticos

---

## DATASETS

**Entrada:** dataset.xlsx (datos originales de accidentes)
**Salida:** clean_dataset.xlsx (datos procesados y listos para modelado)

**Variables clave:**
- Temporales: Fecha_Acc, Hora_Acc, Dia_Semana_Acc, year, month, day
- Espaciales: Latitud, Longitud, Localidad, Direccion
- Gravedad: Gravedad_Indicador_Tradicional (variable objetivo)
- Factores: Con_Moto, Con_Peaton, Con_Velocidad, Con_Embriaguez, etc.

---

## TECNOLOGÍAS UTILIZADAS

- **Análisis de Datos:** pandas, numpy
- **Visualización:** matplotlib, seaborn, folium
- **Machine Learning:** scikit-learn (Random Forest, DBSCAN)
- **Explainable AI:** SHAP
- **Web:** React, Vite, TailwindCSS

---

## FLUJO DE TRABAJO

```
1. dataset.xlsx
   ↓
2. data_wrangling/data_w.ipynb → clean_dataset.xlsx
   ↓
3. Exploratory Analysis/eda.ipynb → Visualizaciones + Insights
   ↓
4. models/models.ipynb → Modelo + Clusters + SHAP
   ↓
5. web_exports/ → Integración con app web
```

---

## CÓMO EJECUTAR

1. **Data Wrangling:**
   ```bash
   jupyter notebook data_wrangling/data_w.ipynb
   ```
   Ejecutar todas las celdas para generar clean_dataset.xlsx

2. **EDA:**
   ```bash
   jupyter notebook "Exploratory Analysis/eda.ipynb"
   ```
   Ejecutar para generar visualizaciones en bogota-mobilityrisk-data-analysis/public/images/

3. **Modelado:**
   ```bash
   jupyter notebook models/models.ipynb
   ```
   Ejecutar para entrenar modelo y generar exportaciones en web_exports/

---

Última actualización: Enero 2026
