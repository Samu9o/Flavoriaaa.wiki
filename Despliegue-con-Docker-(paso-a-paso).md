
### Opción 1: Docker (build + run)

1. Verifica que Docker Desktop esté encendido.

2. Construye la imagen:

```bash
docker build -t flavoria-app:latest .
```

3. Ejecuta el contenedor en modo demo IA (sin API key):

```bash
docker run -d --name flavoria-app -p 3000:3000 -e USE_AI_MOCK=true flavoria-app:latest
```

4. Abre la aplicación:

```text
http://localhost:3000
```

5. Revisa logs si necesitas diagnosticar:

```bash
docker logs -f flavoria-app
```

6. Detén y elimina el contenedor cuando termines:

```bash
docker stop flavoria-app && docker rm flavoria-app
```

### Opción 2: Docker Compose

1. Levanta el servicio:

```bash
docker compose up -d --build
```

2. Verifica logs:

```bash
docker compose logs -f
```

3. Apaga el servicio:

```bash
docker compose down
```

### Variables de entorno en Docker

- `USE_AI_MOCK=true`: fuerza modo mockup para IA.
- `OPENAI_API_KEY`: opcional si luego quieres usar OpenAI real.

Ejemplo para usar API real (desactivar mock):

```bash
docker run -d --name flavoria-app -p 3000:3000 -e USE_AI_MOCK=false -e OPENAI_API_KEY=tu_clave flavoria-app:latest
```

## Estructura relevante

- `lib/communityLogic.ts` → comunidad, roles, perfil y seguimiento
- `lib/marketplaceLogic.ts` → marketplace, restaurantes, menú y compras
- `lib/userContext.tsx` → estado global y persistencia
- `lib/i18n.tsx` → selector de idioma y traducciones
- `lib/nutritionPlanner.ts` → validación y prompt del plan nutricional
- `app/page.tsx` → marketplace traducido
- `app/tendencias/page.tsx` → mapa de Bogotá traducido
- `app/ia/page.tsx` → sección de IA nutricional
- `app/api/nutrition-plan/route.ts` → llamada server-side a OpenAI