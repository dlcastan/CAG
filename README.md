# Sistema CAG (Cache-Augmented Generation)

Notebook de Python (`sistema_cag.ipynb`) para hacer preguntas sobre un documento propio usando OpenAI, aprovechando el **cache de prompts** en vez de un pipeline de retrieval (RAG).

## ¿Qué es CAG?

En vez de trocear el documento y buscar fragmentos relevantes con embeddings (como hace RAG), CAG carga **el documento completo** en el contexto del modelo una sola vez. Como el documento va siempre como el mismo prefijo del prompt, OpenAI lo cachea automáticamente (a partir de 1024 tokens) y las preguntas siguientes sobre ese documento salen más rápido y más baratas.

Conviene cuando:
- El documento entra en la ventana de contexto del modelo.
- Vas a hacer varias preguntas sobre el mismo documento.
- No necesitás la complejidad de un pipeline de vectores.

## Qué hace el notebook, celda por celda

1. **Instala dependencias**: `openai`, `pypdf`, `python-docx`, `tiktoken`.
2. **Pide tu API key** de OpenAI de forma segura (no queda escrita en el notebook).
3. **Carga el documento**: soporta `.txt`, `.pdf` y `.docx`. Se define la ruta en `DOCUMENT_PATH` (en Colab podés subir el archivo directamente con el bloque de upload incluido).
4. **Estima los tokens** del documento con `tiktoken`, para chequear que entra en la ventana de contexto y que supera el mínimo cacheable (1024 tokens).
5. **Arma el prompt del sistema**: el texto completo del documento se inyecta en el mensaje `system`, siempre igual, para que actúe como prefijo cacheable.
6. **Función `ask(pregunta)`**: manda la pregunta al modelo (`gpt-4.1` por defecto), mantiene el historial de la conversación, y muestra cuántos tokens del prompt se sirvieron desde cache.
7. **Ejemplos de uso**: un par de preguntas de prueba ya armadas.
8. **Chat interactivo**: celda opcional para preguntar libremente en un loop hasta escribir `salir`.

## Cómo usarlo

1. Abrí `sistema_cag.ipynb` en Jupyter o Google Colab.
2. En la celda 3, cambiá `DOCUMENT_PATH` por la ruta de tu documento (o subilo con el bloque de Colab).
3. Corré las celdas en orden. Vas a pegar tu API key de OpenAI cuando la pida.
4. Usá `ask("tu pregunta")` o la celda de chat interactivo para consultar el documento.

## Requisitos

- Cuenta y API key de OpenAI (con crédito disponible).
- El documento a consultar (`.txt`, `.pdf` o `.docx`).
