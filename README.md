# Agent PolicyFlow Lite


PolicyFlow Lite es una solución reducida que permite **consultar políticas internas de una empresa** y  **generar resúmenes operativos claros** , utilizando **Inteligencia Artificial Nivel 2** mediante  **RAG (Retrieval-Augmented Generation)** .

El sistema está diseñado para empleados que necesitan  **entender rápidamente una política interna** , sin leer documentos extensos, pero asegurando que la información entregada esté  **estrictamente respaldada por la política oficial** .

El objetivo es implementar un sistema que sea capaz de:

1. Consultar una política interna mediante lenguaje natural.
2. Recuperar información relevante usando RAG.
3. Generar un  **resumen operativo estructurado** .
4. Evidenciar qué partes del documento fueron utilizadas.

## Contexto del Caso de Estudio

### **Caso Operativo**

Carlos trabaja en el área de Talento Humano de una empresa mediana. Frecuentemente recibe preguntas como:

* ¿Cómo funciona la política de trabajo remoto?
* ¿Cuántos días de permiso se pueden solicitar?
* ¿Qué pasos debo seguir para una ausencia justificada?

Las respuestas se encuentran en la  **Política Interna de Recursos Humanos** , un documento largo que pocos leen completo. PolicyFlow Lite se implementa para permitir generar **resúmenes claros y prácticos** de estas políticas, sin alterar su contenido.

## Alcance del Exámen

### **Alcance Funcional**

El sistema deberá permitir:

* Cargar **una única política interna** (por ejemplo, Política de Recursos Humanos).
* Indexar dicha política en una base vectorial.
* Recibir consultas en lenguaje natural.
* Generar un **resumen operativo** basado únicamente en la política cargada.
* Mostrar evidencia del contenido utilizado.

### **Fuera de Alcance**

En este exámen no se requiere:

* Manejo de múltiples políticas.
* Generación de documentos PDF.
* Autenticación o roles.
* Acciones automáticas.
* Interpretación legal o recomendaciones.

## Documento Base

### **Política Interna**

Se trabajará con  **un solo documento** , por ejemplo:

* Política de Recursos Humanos (formato PDF o TXT).

Este documento será la **única fuente de información** del sistema.

### **Proceso de Indexación (RAG)**

El estudiante deberá implementar:

1. Lectura del documento.
2. División en fragmentos semánticos.
3. Generación de embeddings.
4. Almacenamiento en base vectorial.
5. Asociación de metadatos mínimos (nombre de la política).

## Flujo de Consulta y Generación

### **Consulta en Lenguaje Natural**

El usuario realiza una consulta como:

> “Explícame cómo funciona el permiso por calamidad doméstica.”

### **Proceso RAG**

El sistema deberá:

1. Analizar la consulta.
2. Ejecutar búsqueda semántica en la política cargada.
3. Recuperar fragmentos relevantes.
4. Construir un contexto controlado.
5. Generar un resumen operativo usando solo ese contexto.

Si la política no contiene información suficiente, el sistema debe indicarlo.

## Producto Final

### **Resumen Operativo**

El resultado generado deberá tener la siguiente estructura mínima:

* Título del tema consultado
* Descripción clara y concisa
* Pasos o condiciones principales
* Referencia a la política utilizada

El lenguaje debe ser claro, formal y práctico.

qr


### **Evidencia de Respaldo**

El sistema deberá mostrar o registrar:

* Fragmentos recuperados.
* Nombre del documento fuente.
* Consulta realizada.
