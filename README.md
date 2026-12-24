# Predicción de salarios con minería de datos

Proyecto de la asignatura Minería de Datos (Duoc UC). Usa el "Job Salary Prediction Dataset" de Kaggle para encontrar perfiles en el mercado laboral y predecir el salario en USD.

Autores: Francisco Sandoval y Nicko Cortes.

## Datos

Cada fila es un perfil profesional. Las variables principales son cargo (`job_title`), años de experiencia (`experience_years`), nivel educativo (`education_level`), industria (`industry`), tamaño de la empresa (`company_size`), modalidad (`remote_work`) y número de certificaciones (`certifications`).

## Preprocesamiento

- Binary Encoding (`category_encoders`) para variables con muchas categorías, como ubicación y cargo.
- One-Hot Encoding para industria, modalidad, nivel educativo y tamaño de empresa.
- Outliers acotados con winsorización según el rango intercuartílico (IQR), para no perder los salarios altos.
- Variables numéricas estandarizadas con `StandardScaler`.

## Modelos

**Clustering.** K-Means con K=3, elegido con el método del codo y el índice de Silhouette. PCA para ver los clústeres en 2D.

**Regresión.** Regresión lineal múltiple como base y árbol de regresión (CART) como modelo final. CART logra R² sobre 0,81 en prueba y se mantiene estable con particiones de 20%, 30% y 40%.

## Resultados

- La experiencia y el tamaño de la empresa son las variables que más pesan en el salario.
- El número de certificaciones casi no influye.
- La modalidad (remota, híbrida o presencial) no muestra relación clara con el salario.
- El salario se comporta más por tramos que de forma lineal, por eso CART funciona mejor.

## Extras

- Scraping con `BeautifulSoup` de ofertas reales para predecir su salario con el modelo.
- Modelo y escalador exportados con `joblib` (`.pkl`) para servirlos desde una API en Flask.
- Dataset final con clústeres y predicciones exportado para Power BI.

## Archivos

Los notebooks de cada entrega están en `entregas/` (`Entrega_1.ipynb` a `Entrega_3.ipynb` y `Examen.ipynb`).
