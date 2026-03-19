Crea la variable de entorno `OPENAI_API_KEY`.

Si no quieres usar la API key por ahora, puedes forzar el mockup con `USE_AI_MOCK=true`.

### Opción A: archivo `.env.local`
Crea un archivo `.env.local` en la raíz del proyecto con este contenido:

```bash
OPENAI_API_KEY=tu_clave_aqui
USE_AI_MOCK=true
```

### Opción B: PowerShell en Windows
```powershell
setx OPENAI_API_KEY "tu_clave_aqui"
setx USE_AI_MOCK "true"
```

Luego cierra y abre de nuevo la terminal, y reinicia el servidor:

```bash
npm run dev
```
