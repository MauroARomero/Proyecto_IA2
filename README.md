# Clasificación Automática de Imágenes OCT mediante Deep Learning
![imagen](OCT.png)

Este proyecto realiza un análisis experimental del rendimiento de la arquitectura **ResNet50** enfocada en la clasificación automática de imágenes de Tomografía de Coherencia Óptica (OCT) retinales.El objetivo principal es evaluar su capacidad de generalización frente a diferentes configuraciones de hiperparámetros y compararla con otros modelos del estado del arte.

## 👥 Autores
* **Juan Pablo Galvis Pérez**
* **Mauro Alexander Romero Arias** 

---

## 🎯 Objetivo del Proyecto
Evaluar el desempeño de la red neuronal convolucional **ResNet50** en la detección y clasificación de patologías retinales a partir de imágenes OCT bajo diversas configuraciones experimentales[cite: 7].

Las imágenes se clasifican en 4 categorías principales[cite: 16]:
* **CNV** (Neovascularización coroidea)
* **DME** (Edema macular diabético) 
* **DRUSEN** (Depósitos subretinales) 
* **NORMAL** (Sin anomalías retinales) 

---

## 📊 Dataset y Configuración Experimental

### Base de Datos
Se utilizó el dataset público **OCT2017 (Kermany et al.)**, el cual cuenta con un robusto conjunto de **83,484 imágenes de entrenamiento**.

[Dataset](https://www.kaggle.com/datasets/paultimothymooney/kermany2018)

