# Azure Voice Live API - Cliente de Chat de Voz en Tiempo Real

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Azure](https://img.shields.io/badge/Azure-Voice%20Live%20API-0078D4.svg)](https://azure.microsoft.com/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 📋 Descripción

Este proyecto implementa un **cliente de chat de voz en tiempo real** utilizando la **Azure Voice Live API**. Permite mantener conversaciones bidireccionales con agentes de IA a través de audio, con procesamiento avanzado de voz que incluye:

- 🎤 Captura de audio del micrófono en tiempo real
- 🔊 Reproducción de respuestas de voz del agente
- 📝 Transcripción automática de audio (Speech-to-Text)
- 🗣️ Síntesis de voz natural (Text-to-Speech)
- 🎯 Detección semántica de turnos de conversación
- 🔇 Supresión profunda de ruido y cancelación de eco
- 🌐 Comunicación bidireccional mediante WebSocket

## ✨ Características Principales

### Procesamiento de Audio Avanzado
- **Frecuencia de muestreo**: 24 kHz (alta calidad)
- **Formato**: Audio mono, 16-bit PCM
- **Latencia baja**: Transmisión en chunks de 20ms
- **Buffer asíncrono**: Reproducción suave sin interrupciones

### Detección Inteligente de Voz
- **VAD Semántico de Azure**: Detección precisa de actividad de voz
- **Detección de fin de expresión**: Identifica cuando el usuario terminó de hablar
- **Configuración ajustable**: Umbrales de sensibilidad personalizables
- **Padding temporal**: Incluye contexto antes/después de la voz detectada

### Mejoras de Calidad de Audio
- **Supresión profunda de ruido**: Azure Deep Noise Suppression
- **Cancelación de eco**: Procesamiento en servidor
- **Eliminación opcional de muletillas**: Mejora la transcripción

### Autenticación y Seguridad
- **Autenticación keyless**: Microsoft Entra ID (Azure AD)
- **Tokens de acceso**: Autenticación basada en tokens OAuth
- **Múltiples scopes**: Soporte para diferentes servicios de Azure

## 🏗️ Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    Cliente de Voz                            │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐      ┌──────────────┐      ┌───────────┐ │
│  │   Hilo de    │      │   Hilo de    │      │  Hilo de  │ │
│  │   Captura    │      │ Reproducción │      │  Teclado  │ │
│  │   de Audio   │      │   de Audio   │      │           │ │
│  └──────┬───────┘      └──────┬───────┘      └─────┬─────┘ │
│         │                     │                     │        │
│         │  WebSocket          │  WebSocket          │        │
│         │  (Envío)            │  (Recepción)        │        │
│         ▼                     ▼                     ▼        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Gestor de Conexión WebSocket               │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          │ WSS (Secure WebSocket)
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  Azure Voice Live API                        │
├─────────────────────────────────────────────────────────────┤
│  • Detección de Actividad de Voz (VAD)                      │
│  • Transcripción de Voz (STT)                               │
│  • Procesamiento de Lenguaje Natural                        │
│  • Síntesis de Voz (TTS)                                    │
│  • Supresión de Ruido y Cancelación de Eco                  │
└─────────────────────────────────────────────────────────────┘
```

## 📦 Requisitos del Sistema

### Software Requerido
- **Python**: 3.8 o superior
- **Sistema Operativo**: Windows, Linux, macOS
- **Micrófono**: Para captura de audio
- **Altavoces/Audífonos**: Para reproducción de audio

### Servicios de Azure
- **Cuenta de Azure**: Con suscripción activa
- **Azure Voice Live API**: Recurso configurado
- **Azure AI Foundry**: Proyecto y agente configurados
- **Microsoft Entra ID**: Para autenticación

## 🔧 Instalación

### 1. Clonar o Descargar el Proyecto

```bash
git clone <url-del-repositorio>
cd sika-demo-07
```

### 2. Crear Entorno Virtual (Recomendado)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/macOS
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar Dependencias

```bash
pip install -r requirements.txt
```

### Dependencias Principales

```
numpy>=1.21.0                 # Procesamiento de arrays de audio
sounddevice>=0.4.5            # Captura y reproducción de audio
websocket-client>=1.4.0       # Cliente WebSocket
python-dotenv>=0.19.0         # Gestión de variables de entorno
azure-identity>=1.12.0        # Autenticación con Azure
```

## ⚙️ Configuración

### 1. Crear Archivo de Variables de Entorno

Crear un archivo `.env` en la raíz del proyecto:

```env
# Endpoint de Azure Voice Live
AZURE_VOICELIVE_ENDPOINT=https://your-endpoint.azure.com

# Versión de la API
AZURE_VOICELIVE_API_VERSION=2025-10-01

# === Para agent.py (AI Foundry Project) ===
AI_FOUNDRY_PROJECT_NAME=your-project-name
AI_FOUNDRY_AGENT_ID=your-agent-id

# === Para agent_hub.py (AI Hub Connection String) ===
AI_FOUNDRY_AGENT_CONNECTION_STRING=your-connection-string

# === Autenticación con API Key (Opcional - No recomendado) ===
# AZURE_VOICELIVE_API_KEY=your-api-key
```

### 2. Configurar Autenticación de Azure

El proyecto utiliza **DefaultAzureCredential** que intenta múltiples métodos de autenticación en orden:

1. **Variables de entorno** (`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_CLIENT_SECRET`)
2. **Managed Identity** (si se ejecuta en Azure)
3. **Azure CLI** (`az login`)
4. **Visual Studio Code** (extensión de Azure)
5. **Azure PowerShell**

#### Opción Recomendada: Azure CLI

```bash
# Instalar Azure CLI
# https://docs.microsoft.com/cli/azure/install-azure-cli

# Iniciar sesión
az login

# Verificar cuenta activa
az account show
```

### 3. Configuración de Audio (Opcional)

El proyecto usa los dispositivos de audio por defecto del sistema. Para cambiar:

```python
# En agent.py o agent_hub.py, modificar:
stream = sd.InputStream(
    channels=1,
    samplerate=AUDIO_SAMPLE_RATE,
    dtype="int16",
    device=None  # Cambiar por ID del dispositivo
)
```

Para listar dispositivos disponibles:

```python
import sounddevice as sd
print(sd.query_devices())
```

## 🚀 Uso

### Ejecutar el Cliente (Versión AI Foundry Project)

```bash
python agent.py
```

### Ejecutar el Cliente (Versión AI Hub)

```bash
python agent_hub.py
```

### Flujo de Uso

1. **Inicio**: El programa se conecta a Azure Voice Live API
2. **Configuración**: Se establece la sesión con los parámetros configurados
3. **Chat Activo**:
   - Habla al micrófono
   - El agente responde con audio
   - Las transcripciones se muestran en consola
4. **Salir**: Presiona `q` + `Enter` para terminar

### Ejemplo de Sesión

```
Starting the chat ...
Session created: {"type": "session.update", ...}

Received event: session.created
Received event: input_audio_buffer.speech_started
Speech started

	User Input:	Hola, ¿cómo estás?

Received event: response.text.done

	Agent Text Response:	¡Hola! Estoy muy bien, gracias por preguntar. ¿En qué puedo ayudarte hoy?

Received event: response.audio_transcript.done

	Agent Audio Response:	¡Hola! Estoy muy bien, gracias por preguntar. ¿En qué puedo ayudarte hoy?

Press 'q' and Enter to quit the chat.
q
Quitting the chat...
Chat done.
```

## 📁 Estructura del Proyecto

```
sika-demo-07/
├── agent.py                    # Cliente con AI Foundry Project Name
├── agent_hub.py                # Cliente con AI Hub Connection String
├── .env                        # Variables de entorno (no versionar)
├── .env.example                # Plantilla de variables de entorno
├── requirements.txt            # Dependencias de Python
├── README.md                   # Este archivo
├── LICENSE                     # Licencia del proyecto
└── logs/                       # Directorio de logs (se crea automáticamente)
    ├── YYYY-MM-DD_HH-MM-SS_voicelive.log      # Logs técnicos
    └── YYYY-MM-DD_HH-MM-SS_conversation.log    # Transcripciones
```

## 🔍 Diferencias entre agent.py y agent_hub.py

| Característica | agent.py | agent_hub.py |
|---------------|----------|--------------|
| **Método de conexión** | Project Name | Connection String |
| **Parámetro de conexión** | `agent-project-name` | `agent-connection-string` |
| **Scope del token del agente** | `https://ai.azure.com/.default` | `https://ml.azure.com/.default` |
| **Uso recomendado** | AI Foundry Projects estándar | AI Hub con ML workspace |
| **Manejo UTF-8** | Básico | Mejorado con handlers |

### ¿Cuál usar?

- **agent.py**: Si trabajas con **Azure AI Foundry Projects** tradicionales
- **agent_hub.py**: Si trabajas con **Azure AI Hub** o **Azure ML workspaces**

## 🎛️ Parámetros de Configuración Avanzada

### Configuración de Detección de Voz

```python
"turn_detection": {
    "type": "azure_semantic_vad",
    "threshold": 0.3,                    # Sensibilidad: 0.0 (menos) - 1.0 (más)
    "prefix_padding_ms": 200,            # Audio antes del habla (ms)
    "silence_duration_ms": 300,          # Silencio para fin de habla (ms)
    "remove_filler_words": False,        # Eliminar "eh", "um", etc.
    "end_of_utterance_detection": {
        "model": "semantic_detection_v1",
        "threshold": 0.01,               # Confianza de fin de expresión
        "timeout": 2,                    # Timeout máximo (segundos)
    }
}
```

### Configuración de Voz del Agente

```python
"voice": {
    "name": "en-US-Emma2:DragonHDLatestNeural",  # Voz neural de alta calidad
    "type": "azure-standard",                     # Tipo de voz
    "temperature": 0.8,                           # Variabilidad: 0.0 - 1.0
    "speaking-rate": 1                            # Velocidad: 0.5 - 2.0
}
```

#### Voces Disponibles (Ejemplos)

- **Inglés (US)**:
  - `en-US-Emma2:DragonHDLatestNeural` (Femenina, cálida)
  - `en-US-Ava:DragonHDLatestNeural` (Femenina, profesional)
  - `en-US-Andrew:DragonHDLatestNeural` (Masculina, amigable)

- **Español (México)**:
  - `es-MX-Dalia:DragonHDLatestNeural` (Femenina)
  - `es-MX-Jorge:DragonHDLatestNeural` (Masculina)

- **Español (España)**:
  - `es-ES-Elvira:DragonHDLatestNeural` (Femenina)
  - `es-ES-Alvaro:DragonHDLatestNeural` (Masculina)

## 📊 Sistema de Logging

### Logs Generados

1. **Log Técnico** (`YYYY-MM-DD_HH-MM-SS_voicelive.log`)
   - Eventos del sistema
   - Errores y advertencias
   - Información de debugging
   - Estado de conexiones

2. **Log de Conversación** (`YYYY-MM-DD_HH-MM-SS_conversation.log`)
   - Configuración de sesión
   - Transcripciones de usuario
   - Respuestas del agente
   - ID de sesión

### Niveles de Logging

```python
# Cambiar nivel de logging en el código
logging.basicConfig(
    level=logging.DEBUG,  # DEBUG, INFO, WARNING, ERROR, CRITICAL
    ...
)
```

## 🛠️ Solución de Problemas

### Error: "Failed to establish WebSocket connection"

**Causa**: No se pudo conectar al servidor de Azure

**Soluciones**:
1. Verificar que el `AZURE_VOICELIVE_ENDPOINT` es correcto
2. Comprobar conexión a internet
3. Verificar que el servicio de Azure está activo
4. Revisar firewall/proxy que pueda bloquear WebSocket (puerto 443)

### Error: "No module named 'sounddevice'"

**Causa**: Dependencias no instaladas

**Solución**:
```bash
pip install sounddevice
# O instalar todas las dependencias:
pip install -r requirements.txt
```

### Error de Autenticación

**Causa**: Credenciales de Azure no configuradas

**Soluciones**:
1. Ejecutar `az login` si usas Azure CLI
2. Verificar variables de entorno de autenticación
3. Comprobar permisos en Azure (rol de acceso)

### No se Escucha Audio

**Causa**: Dispositivo de audio no configurado correctamente

**Soluciones**:
1. Verificar que el micrófono funciona en otras aplicaciones
2. Comprobar permisos de micrófono del sistema
3. Listar dispositivos: `python -c "import sounddevice as sd; print(sd.query_devices())"`
4. Cambiar dispositivo por defecto en configuración del sistema

### Errores de Codificación UTF-8

**Causa**: Caracteres especiales en transcripciones

**Solución**: Usar `agent_hub.py` que tiene manejo mejorado de UTF-8

### Latencia en Respuestas

**Posibles causas y soluciones**:
1. **Conexión lenta**: Verificar velocidad de internet
2. **Ajustar chunk size**: Modificar `read_size` en `listen_and_send_audio`
3. **Buffer de reproducción**: Ajustar `blocksize` en `AudioPlayerAsync`

## 🔒 Seguridad y Mejores Prácticas

### ⚠️ NUNCA Versionar Credenciales

- ❌ NO incluir `.env` en control de versiones
- ✅ Agregar `.env` a `.gitignore`
- ✅ Usar `.env.example` como plantilla

### Recomendaciones de Seguridad

1. **Usar autenticación keyless**: Preferir tokens sobre API keys
2. **Rotar credenciales**: Cambiar tokens/keys periódicamente
3. **Principio de privilegios mínimos**: Asignar solo permisos necesarios
4. **Monitorear uso**: Revisar logs de Azure para actividad inusual
5. **Cifrado en tránsito**: El proyecto usa WSS (WebSocket Secure)

## 🧪 Desarrollo y Pruebas

### Modo Debug

Cambiar nivel de logging a DEBUG para más información:

```python
logging.basicConfig(
    level=logging.DEBUG,
    ...
)
```

### Pruebas de Audio

```python
# Test de dispositivos de audio
import sounddevice as sd
import numpy as np

# Grabar 3 segundos
duration = 3
recording = sd.rec(int(duration * 24000), samplerate=24000, channels=1, dtype='int16')
sd.wait()

# Reproducir
sd.play(recording, 24000)
sd.wait()
```

## 📈 Rendimiento y Optimización

### Métricas Típicas

- **Latencia de captura**: ~20ms por chunk
- **Latencia de red**: Depende de conexión (típicamente 50-200ms)
- **Latencia de procesamiento Azure**: 100-500ms
- **Latencia total (usuario → respuesta)**: 500ms - 2s

### Optimizaciones Aplicadas

1. **Buffer asíncrono**: Evita bloqueos en reproducción
2. **Threading**: Operaciones concurrentes (captura/reproducción/teclado)
3. **Chunks pequeños**: Transmisión de 20ms reduce latencia inicial
4. **Deque eficiente**: Cola de doble extremo para buffer de audio

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Guías de Contribución

- Mantener compatibilidad con Python 3.8+
- Seguir estilo PEP 8
- Agregar comentarios descriptivos
- Actualizar README si es necesario
- Probar en múltiples plataformas si es posible

## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT. Ver archivo `LICENSE` para más detalles.

## 🆘 Soporte

Para problemas, preguntas o sugerencias:

- **Issues**: Abrir un issue en el repositorio
- **Documentación de Azure**: [Azure Voice Live API Docs](https://learn.microsoft.com/azure/)
- **Azure Support**: [Azure Support Portal](https://azure.microsoft.com/support/)

## 📚 Referencias

- [Azure Voice Live API Documentation](https://learn.microsoft.com/azure/)
- [Azure AI Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Microsoft Entra ID Authentication](https://learn.microsoft.com/entra/identity/)
- [Azure Identity SDK for Python](https://learn.microsoft.com/python/api/azure-identity/)
- [WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)

## 🎯 Roadmap

### Versión Futura (Planeado)

- [ ] Soporte para múltiples idiomas en configuración
- [ ] Interfaz gráfica de usuario (GUI)
- [ ] Grabación de conversaciones completas
- [ ] Métricas de rendimiento en tiempo real
- [ ] Modo de prueba con audio pregrabado
- [ ] Docker containerization
- [ ] CI/CD pipeline
- [ ] Tests unitarios y de integración

## 🙏 Agradecimientos

- **Microsoft Azure** por la Voice Live API
- **Comunidad de Python** por las excelentes librerías
- **Contribuidores** del proyecto

---

**Última actualización**: 2025-10-28

**Versión**: 1.0.0

Desarrollado con ❤️ utilizando Azure Voice Live API
