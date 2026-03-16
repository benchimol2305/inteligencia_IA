# Detector de Emociones Faciales

**Proyecto:** Sistema de reconocimiento facial y detección de emociones en tiempo real.

**Autor:** César Benchimol
**Cédula:** 32039154

## Descripción

Este proyecto es una aplicación de escritorio en Python que:
- Captura la imagen de la cámara web.
- Registra personas con nombre, apellido y email.
- Detecta el rostro y predice la emoción dominante (felicidad, tristeza, enojo, sorpresa, neutral, miedo, disgusto).
- Muestra una interfaz con pestañas de registro, detección y reportes.
- Guarda el historial de detecciones en SQLite.

## Funcionalidades principales

1. **Registro de Personas**
   - Ingresar nombre/apellido/email.
   - Capturar y guardar foto de la persona.
   - Control de duplicados por nombre.

2. **Detección en Tiempo Real**
   - Iniciar/detener detección desde la cámara.
   - Mostrar recuadros y etiquetas con nombre, emoción y confianza.
   - Guardar cada detección en la base de datos.

3. **Reporte de Detecciones**
   - Ver historial de detecciones con nombre, emoción, confianza y fecha.
   - Actualizar tabla con los últimos resultados.

## Requisitos

- Python 3.11+
- Biblioteca `opencv-python`
- Biblioteca `deepface`
- Biblioteca `Pillow`
- Biblioteca `tf-keras`
- Biblioteca `pandas`
- Biblioteca `numpy`

## Uso

1. Clona o descarga el proyecto.
2. Instala dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Ejecuta:
   ```bash
   python main.py
   ```
4. Sigue estos pasos en la app:
   - Registra una persona en la pestaña REGISTRO.
   - Ve a DETECCIÓN y presiona INICIAR DETECCIÓN.
   - Revisa REPORTES y presiona ACTUALIZAR TABLA.

## Estructura de archivos

- `main.py`: Lógica de interfaz Tkinter y flujo principal.
- `modules/recognition.py`: Motor de análisis facial con DeepFace.
- `modules/database_mgr.py`: Manejo de SQLite para historial.
- `requirements.txt`: Dependencias.

---

### Notas

Este README está creado por César Benchimol (32039154) como guía completa del proyecto y cómo usarlo.
