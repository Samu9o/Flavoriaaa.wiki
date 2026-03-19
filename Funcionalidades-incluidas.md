### HU01
Como administrador, quiero asignar roles de **Moderador** y **Soporte**, para descentralizar la gestión de la comunidad.

### HU02
Como usuario, quiero registrarme y gestionar mi perfil con **etiquetas de especialidad**, para que la comunidad identifique mi nivel de experticia.

### HU03
Como usuario, quiero seguir a otros cocineros y ver sus actualizaciones en un **feed personalizado**.

### HU07
Como usuario restaurante, quiero crear restaurantes y publicar productos en su menú.

### HU08
Como usuario consumidor, quiero comprar productos publicados por otras cuentas restaurante.

### HU09
Como usuario, quiero ver tendencias con un mapa de Bogotá y el ranking de restaurantes más vendidos.

### HU10
Como usuario, quiero cambiar el idioma de la interfaz entre **español, inglés y francés** desde la barra superior.

**Incluye:**
- selector de idioma persistente en `localStorage`
- navegación principal traducida
- página principal traducida
- tendencias traducidas
- nueva sección de IA traducida

### HU11
Como usuario, quiero generar un **plan nutricional especializado** con OpenAI usando altura, peso y objetivos alimentarios.

**Incluye:**
- nueva página `/ia`
- formulario con altura, peso, edad opcional, actividad, preferencias y restricciones
- validación para evitar objetivos extremos o riesgosos
- llamada server-side a `/api/nutrition-plan`
- integración con la API de OpenAI mediante `OPENAI_API_KEY`
- modo demo automático (mockup) si la API key no está configurada
- modo demo forzado con `USE_AI_MOCK=true`