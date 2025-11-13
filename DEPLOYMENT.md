# SmartFlow AI - Guía de Despliegue

## 📋 Requisitos del Sistema

- n8n v1.0.0 o superior
- Node.js v18 o superior (para n8n self-hosted)
- Cuenta de Google Workspace o Gmail
- API Key de Google Gemini
- Cuenta de Bubble.io (para modificar el frontend)

## 🔐 Configuración de Credenciales

### 1. Google Gemini API

1. Ve a [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Crea una nueva API key
3. En n8n, agrega las credenciales:
   - Tipo: Google PaLM API
   - API Key: [tu-api-key]

### 2. Google Sheets OAuth2

1. Ve a [Google Cloud Console](https://console.cloud.google.com/)
2. Crea un proyecto o selecciona uno existente
3. Habilita la API de Google Sheets
4. Crea credenciales OAuth 2.0
5. En n8n, conecta con OAuth2:
   - Client ID: [tu-client-id]
   - Client Secret: [tu-client-secret]
   - Scopes necesarios: `https://www.googleapis.com/auth/spreadsheets`

### 3. Gmail OAuth2

1. En el mismo proyecto de Google Cloud
2. Habilita la Gmail API
3. Usa las mismas credenciales OAuth 2.0 o crea unas nuevas
4. En n8n, conecta con OAuth2:
   - Scopes necesarios: `https://www.googleapis.com/auth/gmail.send`

## 📥 Importación de Workflows

### Método 1: Importación directa en n8n

1. Abre tu instancia de n8n
2. Ve a **Workflows** > **Import from File**
3. Selecciona `workflow_chatbot_.json`
4. Repite para `workflow_notificacion_email.json`

### Método 2: Importación por URL (n8n Cloud)

1. En n8n, ve a **Workflows** > **Import from URL**
2. Usa la URL del archivo raw de GitHub

## 🔗 Configuración de Google Sheets

### Para el Chatbot (FAQ Database)

Crea una hoja de Google Sheets con la siguiente estructura:

| Pregunta | Respuesta |
|----------|-----------|
| ¿Qué tipo de procesos empresariales puede automatizar su empresa? | Automatizamos tareas repetitivas como gestión de correos... |
| ... | ... |

**ID actual:** `1fLpwrsqX7SIEql9CGlELqzC8UUQjAsd31t0i6_NUufQ`

Si creas una nueva hoja:
1. Copia el ID de la URL: `https://docs.google.com/spreadsheets/d/[ESTE-ES-EL-ID]/edit`
2. Actualiza el nodo "Get row(s) in sheet in Google Sheets" en el workflow del chatbot

### Para el Formulario de Contacto

Crea un formulario de Google Forms conectado a una hoja con estas columnas:

| Marca temporal | Por favor, introduce tu nombre | Descripción detallada del problema /solicitud |
|----------------|--------------------------------|-----------------------------------------------|
| 2025-11-13 10:30:00 | Juan Pérez | Necesito ayuda con... |

**ID actual:** `1l96fhCUbKUxYk6AY1QcacZLaBmgGAfZWk6GzN7oLTGI`

## 🌐 Integración con Bubble.io

### Configurar el Chatbot

1. En n8n, activa el workflow del chatbot
2. Copia la URL del webhook (aparece en el nodo "When chat message received")
3. En Bubble.io:
   - Agrega un elemento de chat
   - Configura un API Connector
   - Método: POST
   - URL: [webhook-url-de-n8n]
   - Body type: JSON
   - Body:
     ```json
     {
       "chatInput": "<mensaje>",
       "sessionId": "<dynamic-user-id>"
     }
     ```

### Configurar el Formulario

1. En Bubble.io, crea un formulario con los campos:
   - Nombre
   - Descripción del problema/solicitud
2. Conecta el formulario a Google Forms o directamente a Google Sheets
3. Asegúrate de que las respuestas se guarden en la hoja correcta

## ✅ Verificación del Sistema

### Test del Chatbot

1. Envía un mensaje de prueba al webhook:
   ```bash
   curl -X POST [webhook-url] \
     -H "Content-Type: application/json" \
     -d '{"chatInput":"Hola","sessionId":"test123"}'
   ```

2. Deberías recibir una respuesta del tipo:
   ```json
   {
     "output": "¡Hola! Soy SmartFlow AI. ¿En qué puedo ayudarte hoy?"
   }
   ```

### Test de Notificaciones Email

1. Añade manualmente una fila a la hoja de Google Sheets del formulario
2. Espera hasta 1 minuto (frecuencia del trigger)
3. Verifica que llegue el email a hugo.cabero.01@uie.edu

## 🔧 Personalización

### Cambiar el destinatario del email

En `workflow_notificacion_email.json`, modifica el nodo "Send a message":
```json
"sendTo": "tu-email@ejemplo.com"
```

### Ajustar la personalidad del chatbot

En `workflow_chatbot_.json`, modifica el campo `systemMessage` del nodo "AI Agent" para cambiar las instrucciones y el tono del chatbot.

### Modificar la frecuencia de notificaciones

En el nodo "Google Sheets Trigger" del workflow de notificaciones, cambia:
```json
"pollTimes": {
  "item": [
    {
      "mode": "everyX" // Opciones: everyMinute, every5Minutes, etc.
    }
  ]
}
```

## 🐛 Solución de Problemas

### El chatbot no responde

- Verifica que el workflow esté activo
- Comprueba las credenciales de Google Gemini
- Revisa que la hoja de Google Sheets sea accesible
- Mira los logs de ejecución en n8n

### No llegan las notificaciones por email

- Verifica las credenciales de Gmail
- Comprueba que el workflow esté activo
- Revisa los permisos de la hoja de Google Sheets
- Mira los logs de ejecución en n8n

### Error de autenticación en Google Sheets

- Reautoriza las credenciales OAuth2
- Verifica que los scopes sean correctos
- Comprueba que las APIs estén habilitadas en Google Cloud Console

## 📞 Soporte

Para problemas técnicos o consultas, usa el formulario de contacto en la aplicación web.

---

**Última actualización:** Noviembre 2025
