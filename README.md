# automatizacion-facturacion-n8n
Proyecto final para la Diplomatura en IA Aplicada - Automatización de envío de facturación con n8n
# Sistema Automatizado de Gestión de Facturación y Notificaciones de Pago

Este proyecto consiste en el desarrollo e implementación de un flujo de trabajo automatizado diseñado para optimizar el ciclo de facturación y cobranza en entornos digitales de gestión. Utilizando la plataforma de integración **n8n**, la solución unifica herramientas de hojas de cálculo, almacenamiento en la nube y correo electrónico para eliminar tareas manuales repetitivas, mitigar errores operativos y acelerar los tiempos de procesamiento.

## ¿Para qué sirve?
En la gestión administrativa tradicional, la emisión de comprobantes, la búsqueda de archivos adjuntos y el envío personalizado de correos consumen tiempo valioso y son propensos a fallos humanos (como adjuntar un archivo incorrecto o escribir mal una dirección de correo). 

Esta automatización sirve para:
* **Centralizar y procesar en tiempo real:** Detectar eventos de facturación de manera inmediata.
* **Garantizar la precisión de los datos:** Vincular de forma exacta los clientes con sus comprobantes correspondientes.
* **Reducir costos operativos:** Liberar al equipo de tareas mecánicas para que puedan enfocarse en el análisis estratégico y la toma de decisiones.

---

## ¿Qué hace el proyecto? (Arquitectura del Flujo)

El flujo de trabajo automatiza el extremo completo del proceso (End-to-End) a través de los siguientes nodos y etapas lógicas:

1. **Disparador (Webhook):** Funciona como el receptor inicial que activa la automatización cuando se genera un evento externo o una solicitud de procesamiento.
2. **Lectura de Datos (Google Sheets):** Conecta con la planilla de cálculo `Facturación Aurea`. Extrae la información esencial de la fila correspondiente, incluyendo el nombre del comprobante (`FACTURA`) y la dirección de destino (`CORREO ELECTRONICO`).
3. **Búsqueda Dinámica (Google Drive - Search):** Utiliza los metadatos obtenidos de la hoja de cálculo para buscar de forma exacta el archivo de la factura dentro del almacenamiento en la nube.
4. **Descarga de Comprobante (Google Drive - Download):** Descarga el archivo específico de la factura encontrado en el paso anterior y lo convierte en un objeto binario listo para ser transferido.
5. **Descarga de Documentación Estática (Google Drive - Download 1):** De forma paralela o secuencial, el sistema descarga un archivo fijo e institucional con los datos de transferencia (`DATOS BANCARIOS.docx`).
6. **Despacho Automatizado (Gmail):** Redacta y envía un correo electrónico personalizado a la dirección del cliente obtenida en el paso 2. El mensaje incluye un cuerpo formal preestablecido y adjunta automáticamente ambos archivos: la factura específica del período y el instructivo de datos bancarios.

---

## Evolución del Proyecto y Proceso de Desarrollo

Siguiendo las buenas prácticas del desarrollo ágil y de la gestión de entornos digitales, el proyecto no se construyó en un solo bloque, sino que atravesó distintas fases de maduración que se encuentran registradas en la historia de este repositorio:

* **Versión 1 (Borrador / Maqueta):** Diseño lógico del flujo. Se mapearon los servicios requeridos (n8n, Drive, Gmail) y se crearon credenciales de prueba utilizando datos estáticos para verificar la factibilidad de la integración.
* **Versión 2 (Mapeo Dinámico):** Se integró el nodo de Google Sheets para extraer información en tiempo real, reemplazando las variables fijas por lecturas dinámicas (`$json.FACTURA`).
* **Versión 3 (Producción / Versión Funcional):** Implementación del doble adjunto binario en el nodo de Gmail, asegurando que el cliente reciba tanto la documentación variable como la estática en un único flujo sin interrupciones.

---

## ¿Cómo se usa?

Para replicar o implementar esta automatización en otro entorno de gestión, seguí estos pasos:

### Requisitos Previos
* Una instancia de **n8n** (ya sea local, self-hosted o n8n Cloud).
* Cuenta de Google con acceso a Google Drive, Google Sheets y Gmail.
* Habilitar las APIs correspondientes en Google Cloud Console y configurar el protocolo OAuth2.

### Pasos para la Importación
1. Descargá el archivo `automatizacion_facturacion.json` presente en este repositorio.
2. Abrí tu interfaz de n8n y creá un nuevo flujo de trabajo (*Workflow*).
3. Hacé clic en el menú de opciones (tres puntos en la esquina superior derecha) y seleccioná **Import from File** (Importar desde archivo). Seleccioná el archivo `.json` descargado.
4. **Configuración de Credenciales:**
   * Entrá a los nodos de **Google Sheets**, **Google Drive** y **Gmail**.
   * Vinculá tus propias credenciales OAuth2 autorizadas para esos servicios.
5. **Personalización de Orígenes:**
   * En el nodo de Google Sheets, asegurate de apuntar al ID de tu propia hoja de cálculo de control.
   * Modificá el ID del archivo estático en el nodo `Download file1` para que coincida con tu documento de datos bancarios.
6. Activá el flujo presionando **Active** (en la parte superior derecha). El sistema ya estará operativo y escuchando peticiones.
