# RAG + Gemini + Agentes (Tenerife Assistant)

Este proyecto implementa un sistema de RAG (Retrieval-Augmented Generation) combinado con Google Gemini y agentes con búsqueda web, capaz de:

* Responder preguntas usando un PDF (guía de Tenerife).
* Recuperar información relevante mediante embeddings.
* Mantener conversaciones con memoria.
* Usar herramientas de búsqueda en la web para información actualizada (ej. clima).

## Características
* Carga y análisis de documentos PDF.
* División en chunks con solapamiento.
* Búsqueda semántica con embeddings de Gemini.
* Respuestas con LLM (gemini-2.5-flash).
* Sistema de prompts tipo RAG con control de alucinaciones.
* Chat conversacional con historial (Google GenAI).
* Agente con búsqueda web para consultas en tiempo real.

## Instalación
* Clonar repositorio.
* Crear entorno virtual.
* Instalar dependencias (`requirements.txt`).
* Configuración de API Key: 
    * Crea un archivo llamado apikey.env
    * Añadir una variable GOOGLE_API_KEY con el valor de ña API Key.

## Tecnologías usadas
* LangChain.
* Google Gemini.
* PyPDF.
* Embeddings de Gemini (gemini-embedding-001).
* Agents + WebSearchTool.

## Informe final
El diseño de la solución se basa en una arquitectura RAG (Retrieval-Augmented Generation) que combina procesamiento de documentos PDF, generación de embeddings con Gemini y recuperación semántica mediante un vector store en memoria, integrado posteriormente con un modelo generativo para producir respuestas contextualizadas en español. A nivel técnico, se han tomado decisiones como el uso de `RecursiveCharacterTextSplitter` para mejorar la granularidad del contexto, embeddings de Google para asegurar buena representación semántica y un almacenamiento en memoria para simplificar el prototipo sin dependencias externas. Los resultados obtenidos permiten responder preguntas sobre el contenido del PDF de forma coherente y relevante, además de incorporar un agente separado con búsqueda web para consultas en tiempo real. Sin embargo, el sistema presenta limitaciones como la falta de persistencia del índice vectorial, dependencia de conexión a API externas y posible pérdida de precisión en documentos grandes o mal segmentados. Como mejora futura, se propone integrar una base vectorial persistente (FAISS o Chroma), añadir una API backend con FastAPI, optimizar el chunking semántico y ampliar el sistema a múltiples documentos con control de versiones y evaluación de calidad de respuestas.