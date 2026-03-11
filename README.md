# Aplicación de Técnicas de Inteligencia Artificial Explicable (XAI) en Modelos de Deep Learning para la Detección de Malezas en Cultivos de Papa

Este repositorio contiene la implementación y auditoría de explicabilidad de un modelo de segmentación semántica diseñado para la agricultura de precisión. La investigación se centra en la transparencia de los modelos de "caja negra" aplicados a la detección de especies vegetales en cultivos de papa (*Solanum tuberosum L.*).

## 📊 Resumen de la Investigación
El proyecto utiliza una arquitectura **Attentive DeepLabv3+** con un codificador (backbone) **EfficientNetV2-S**. Mediante la metodología CRISP-DM adaptada, se integraron técnicas de **IA Explicable (XAI)** para validar las decisiones del modelo, asegurando que el sistema se enfoque en características morfológicas reales y no en sesgos del entorno.

## 🚀 Innovaciones y Optimización
Para superar las limitaciones de los modelos estándar, se implementaron dos estrategias clave:
* **Salto de Resolución:** Incremento de la resolución de entrada a **256x256 píxeles** para capturar detalles finos en los bordes de las hojas.
* **Stochastic Weight Averaging (SWA):** Técnica de promediado de pesos para mejorar la robustez ante variaciones de iluminación y ruido en el campo.

## 🛠️ Stack Tecnológico
* **Deep Learning:** PyTorch, EfficientNetV2-S, DeepLabv3+.
* **Técnicas XAI:** Grad-CAM, Score-CAM, SHAP y LIME.
* **Procesamiento de Datos:** Albumentations, OpenCV.
* **Infraestructura:** Kaggle GPU T4.

## 📈 Resultados del Modelo
El modelo optimizado (Escenario B) demostró una mejora significativa en la capacidad de generalización:

| Métrica | Modelo Base | Modelo Optimizado (SWA) | Mejora |
| :--- | :--- | :--- | :--- |
| **mIoU Global** | 81.08% | **86.19%** | **+5.11%** |
| **Accuracy General** | 97.71% | **98.16%** | **+0.45%** |
| **IoU en "Otras Malezas"** | 56.39% | **73.22%** | **+16.83%** |

*La auditoría XAI confirmó una **robustez superior a 0.96 (SSIM)**, validando que el modelo ignora el suelo y las sombras para centrarse exclusivamente en la biomasa vegetal.*

## 📂 Dataset: Weeds in Potato Fields v2
El dataset incluye imágenes aéreas capturadas con drones en **San Gabriel, El Ángel y Cotacachi (Ecuador)**. Clasifica 6 categorías semánticas:
1. Fondo (Suelo/Sombras)
2. Lengua de Vaca (*Rumex obtusifolius*)
3. Diente de León (*Taraxacum officinale*)
4. Kikuyo (*Cenchrus clandestinus*)
5. Otras Malezas
6. Papa (Cultivo)

---
**Autor:** Zámyr Alexander Guevara Terán  
**Institución:** Universidad Técnica del Norte (UTN) - Carrera de Software  
**Director:** PhD. Iván Danilo García Santillán  
**Año:** 2026
