# 🎵 Assistant for Musical Interval Training

Una herramienta interactiva construida en **Purr Data** diseñada para facilitar el estudio, la identificación y el entrenamiento auditivo de intervalos musicales mediante procesamiento en tiempo real.

---

## 📌 Descripción General

Este patch de Purr Data opera como una calculadora y guía interactiva de intervalos musicales. Al seleccionar una nota de referencia (fundamental), el sistema procesa dinámicamente las relaciones interválicas correspondientes, calculando automáticamente los códigos MIDI y permitiendo una rápida visualización y verificación acústica de cada nota.

---

## 🛠️ Funcionalidades Principales

* **Selección Dinámica de Fundamental:** Determina la nota de origen para establecer la tónica del análisis.
* **Cálculo de Códigos MIDI:** Visualización instantánea de los valores MIDI asociados a cada intervalo generado a partir de la fundamental.
* **Recálculo en Tiempo Real:** Al cambiar la nota base, toda la matriz de intervalos se actualiza automáticamente.
* **Marcado e Interacción Directa:** Posibilidad de seleccionar o destacar intervalos haciendo clic directamente en el número MIDI o en el nombre de la nota.

---

## 🚀 Modo de Uso

1. **Establecer la Nota Fundamental:** Selecciona la nota de origen que servirá como base para el análisis.
2. **Consultar los Intervalos:** Revisa los códigos MIDI y nombres de las notas resultantes en la interfaz.
3. **Interactuar con el Patch:** Haz clic sobre cualquier número MIDI o nombre de nota para marcarla o audicionarla según tus necesidades de práctica.

---

## 💻 Requisitos del Sistema

* **Purr Data** (Pd-l2ork v2.x o superior)
