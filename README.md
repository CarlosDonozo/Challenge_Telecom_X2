
# Instrucciones simplificadas – Pipeline TelecomX2 (español, sin eñes)

Este flujo ejecuta un pipeline 

## 1) Entrada de datos
- Lee el dataset desde la URL pública configurada en `URL`.
- No se modifica el archivo en origen; todo se hace en memoria.  

## 2) Transformacion 
- Renombra columnas a una **convencion comun** (p. ej., `Charges.Monthly → ChargesMonthly`, `tenure → Tenure`).
- Estandariza categorias (p. ej., `No internet service → No`, `MultipleLines: No phone service → No`).
- Convierte tipos (`Tenure` a entero; `ChargesMonthly` a float) y **filtra** `Churn` a `{Yes, No}`.
- Genera `salidas/datos_tratados_like_es.csv` con los cambios.

## 3) EDA
- Calcula y guarda la **correlacion numerica** (incluye `churn_bin`) en `fig_export/corr_numericas.png`.
- Grafica la **distribucion de churn** en `fig_export/churn_share.png`.

## 4) Crosstabs y Chi‑cuadrado
- Crea tablas de proporcion de churn por cada categoria y las guarda en `salidas/crosstabs_conteos.csv`.
- Calcula **Chi‑cuadrado** para rankear categoricas y exporta `salidas/chi2_ranking.csv`.

## 5) Encoding y visualizaciones
- Aplica **One‑Hot Encoding** (`drop_first=True`) a categoricas **excluyendo `id_cliente`**.
- Genera heatmap de **correlacion codificada** y **boxplots** (`tenencia`/`cargos_mensuales` vs `churn`) en `fig_export/`.
- Si hay demasiadas columnas, usa **Top‑K** automaticamente (controlado por `HEATMAP_TOPK`).

## 6) Modelado y evaluacion
- Separa datos en **70/30** (estratificado).
- Escala **solo** `tenencia` y `cargos_mensuales` para **Regresion Logistica**.
- Entrena **Regresion Logistica** y **Random Forest (100 arboles)**.
- Reporta **accuracy, precision, recall, F1** y guarda **matrices de confusion** (`fig_export/cm_*.png`).
- Calcula y guarda **ROC/AUC** comparativa (`fig_export/roc_comparativa.png`).

## 7) Export de modelos y metricas
- Guarda ambos modelos: `models_export/logistica.pkl` y `models_export/random_forest.pkl`.
- Elige el **campeon por F1 (test)** y lo exporta como `models_export/champion_<modelo>.pkl`.
- Escribe `models_export/metrics.json` con metricas de train/test y AUC.

## 8) Interpretabilidad y conclusiones
- Exporta Top‑10 **coeficientes** (LR) y **importancias** (RF) en `fig_export/top10_*.png`.
- Genera **CONCLUSIONES_TelecomX2.md** con hallazgos y acciones sugeridas.

---
### Parametros utiles
- `URL`: ruta al CSV de entrada.
- `HEATMAP_TOPK`: cantidad maxima de variables en el heatmap codificado (usa `None` para completo).

### Notas
- `id_cliente` **no** se usa ni en chi‑cuadrado, ni en encoding, ni en modelado para evitar fuga de informacion.
- Todas las variables del **codigo** estan en **espanol** y **sin eñes/tildes**
