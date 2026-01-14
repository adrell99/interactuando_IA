# Talking Bear - Oso Interactivo (Flutter App)

Una app divertida en Flutter para niños con un oso polar animado simpático (inspirado en Talking Tom y el búho Lily de Duolingo). Los niños hablan al oso, él escucha, piensa y responde con voz generada + animaciones lindas (saluda, mueve la cabeza, habla).

## Demo en vivo
- Animación Rive usada: [https://rive.app/community/5628-11215-wave-hear-and-talk](https://rive.app/community/5628-11215-wave-hear-and-talk)
- Prueba la demo web (¡dale permiso al micrófono!): [https://interactingbear.jackjapar.com/](https://interactingbear.jackjapar.com/)

## Tecnologías principales
- Flutter → multiplataforma (Android, iOS, web, desktop)
- Rive → animaciones vectoriales fluidas
- Riverpod → manejo de estado
- speech_to_text → reconocimiento de voz del dispositivo
- Groq API → inferencia rápida para generar respuestas (modelos abiertos)
- xAI API (Grok) → generación de respuestas inteligentes y divertidas
- Google Cloud Text-to-Speech → voz natural para las respuestas del oso
- AWS CDK → despliegue fácil de la versión web

## Requisitos
- Flutter 3.24+ (probado en 3.35.6)
- Clave API de **Groq**: [https://console.groq.com/keys](https://console.groq.com/keys) (regístrate gratis, crea clave)
- Clave API de **xAI** (para Grok): [https://console.x.ai/](https://console.x.ai/) → ve a API Keys
- Clave API de **Google Cloud Text-to-Speech**:
  1. Ve a [https://console.cloud.google.com/](https://console.cloud.google.com/)
  2. Crea un proyecto nuevo (o usa uno existente)
  3. Busca "Text-to-Speech" en la barra de búsqueda → habilita la API (Cloud Text-to-Speech API)
  4. Ve a "Credenciales" (Credentials) → + Crear credenciales → API key (o Service Account para más seguridad)
  5. Copia la clave generada (formato: AIzaSy...)
  - Guía oficial en español: [https://cloud.google.com/text-to-speech/docs/apis?hl=es-419](https://cloud.google.com/text-to-speech/docs/apis?hl=es-419)
  - Nota: Hay un tier gratuito generoso, pero agrega facturación para activar (no cobra si no excedes límites).

## Cómo empezar (Getting Started)
1. Clona el repo:
   ```bash
   git clone https://github.com/adrell99/proyecto_IA.git
   cd proyecto_IA