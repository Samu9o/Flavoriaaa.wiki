### Marketplace
- entra con una cuenta restaurante
- ve a `/perfil`
- crea un restaurante y publica productos
- cambia a una cuenta consumidor
- compra productos desde `/`

### Tendencias
- ve a `/tendencias`
- revisa el mapa y el ranking lateral

### Idiomas
- usa el selector de idioma de la barra superior
- cambia entre `Español`, `English` y `Français`

### IA nutricional
- ve a `/ia`
- completa altura, peso y objetivo alimentario
- genera el plan nutricional
- si falta la API key, la página mostrará el mensaje de configuración

## Pruebas

```bash
npm test -- --runInBand
```

## Evidencia de cumplimiento (3*N, i18n, a11y, IA)

- Prototipos navegables: existen 9 rutas de página navegables (`app/*/page.tsx`) y se valida automáticamente el criterio `3*N` con `N=3` en `__tests__/compliance.test.ts`.
- i18n: soporte en `es`, `en`, `fr` con selector persistente y pruebas de traducción (`__tests__/hu10.test.ts` y `__tests__/compliance.test.ts`).
- a11y: se agregó validación automática con `jest-axe` en `__tests__/a11y.test.tsx` para navegación, IA y tendencias.
- IA: se valida existencia de vista y backend (`app/ia/page.tsx` y `app/api/nutrition-plan/route.ts`) en `__tests__/compliance.test.ts`.

## Validación de tipos

```bash
npm run typecheck
```
