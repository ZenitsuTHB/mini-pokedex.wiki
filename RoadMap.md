Welcome to the mini-pokedex wiki!
<img width="1425" height="292" alt="image" src="https://github.com/user-attachments/assets/0f2bbee1-5773-49b6-93d5-816785038bd6" />

# Prova Frontend Hackató

## Mini Pokédex RoadMap

### Resumen ejecutivo

Construir una SPA con **React 18+ + TypeScript (recomendado)** que consuma la PokéAPI para mostrar los 50 primeros Pokémon, con búsqueda en vivo, filtros por tipo, detalle de cada Pokémon y manejo de errores/carga. Opcionalmente añadirás favoritos (localStorage), tests, y polish (animaciones, accesibilidad, PWA). El repositorio deberá incluir `README.md` y `ANALISI.md` y cumplir los criterios de evaluación.

### Mapa del proyecto (roadmap — orden de trabajo)

Sigue estos pasos en orden — cada bloque contiene tareas concretas y checklists de aceptación:

1. Preparación del repo y scaffolding
2. Arquitectura y estructura de carpetas
3. Data layer: cliente API + cache básico
4. Layout & diseño base (UI kit)
5. Lista principal: fetch + render 50 Pokémon
6. Búsqueda en vivo (debounce)
7. Filtro por tipo (scroll horizontal)
8. Página de detalle del Pokémon
9. Loading + manejo de errores globales
10. Favoritos (opcional pero recomendado)
11. Tests (unit / integration)
12. Calidad de código: ESLint, Prettier, commits significativos
13. Documentación: README + [ANALISI.md](http://analisi.md/)
14. Deploy y checklist de entrega
15. Polish final (a11y, animaciones, performance)

### 1) Preparación del repo y scaffolding

- **Decisión técnica (recomendada):** React 18 + TypeScript + Vite + React Router + TanStack Query (React Query) + Tailwind CSS.
- Comandos iniciales (ejemplo):

```bash
# crea el proyecto
npm create vite@latest mini-pokedex -- --template react-ts
cd mini-pokedex
npm install

# dependencias recomendadas
npm install react-router-dom @tanstack/react-query axios

# dev tools
npm install -D tailwindcss postcss autoprefixer eslint prettier eslint-config-prettier eslint-plugin-react jest @testing-library/react @testing-library/jest-dom vitest
```

- Inicializa git: `git init`, crea `.gitignore`, primer commit `feat: init project - vite + ts`.

**Checklist:**

- Repo inicial con `package.json`, `tsconfig.json`, `.gitignore`.
- Tailwind configurado (si lo eliges) o setup SCSS listo.

### 2) Arquitectura y estructura de carpetas (profesional y escalable)

Propongo esta estructura mínima y limpia:

```jsx
src/
api/               # cliente API (axios/fetch) + endpoints
pokemon.ts
app/
providers.tsx    # QueryClientProvider, ThemeProvider
pages/
Home.tsx
PokemonDetail.tsx
components/
UI/              # Button, Badge, Spinner, Card...
PokemonCard.tsx
SearchInput.tsx
TypeFilter.tsx
hooks/
useDebounce.ts
context/
favorites.tsx    # (opcional) context for favorites
styles/
globals.css
utils/
format.ts
tests/
main.tsx
```

**Decisión de separación:** lógica de fetching en `api/`, UI pura en `components/`, estado global leve en `context/` o React Query para cache.

### 3) Data layer: cliente API + caché

- Implementa un wrapper `api/pokemon.ts` con funciones:
    - `getPokemons(limit = 50)` → `GET /pokemon?limit=50`
    - `getPokemonById(idOrName)` → `GET /pokemon/{id}`
    - `getTypes()` → `GET /type`
- Usa **React Query** para caching, revalidación y carga optimista opcional.
- Maneja errores y estados (isLoading, isError).

Ejemplo de contrato (TypeScript

// api/pokemon.ts (esquema simple)
import axios from 'axios';
const api = axios.create({ baseURL: 'https://pokeapi.co/api/v2' });

export const getPokemons = (limit = 50) => api.get(`/pokemon?limit=${limit}`);
export const getPokemon = (idOrName: string|number) => api.get(`/pokemon/${idOrName}`);
export const getTypes = () => api.get('/type');

**Checklist:**

- Endpoints funcioanndo localmente (prueba en consola).
- Manejo de errores (catch + throw con mensajes claros).

### 4) Layout & diseño base (UI kit)

- Define tokens (espaciados, tipografías, colores). Usa Tailwind o SCSS modular.
- Crea componentes reutilizables: `Card`, `Badge`, `Spinner`, `IconButton`.
- Diseña la grid/lista de Pokémon (cards responsivas opcionales).

**Acceptance:** la UI debe ser coherente, con componentes reutilizables.

### 5) Lista principal: mostrar 50 Pokémon

- Usa `getPokemons(50)`. Ten en cuenta que la respuesta inicial incluye `name` y `url` (para obtener detalle si quieres la imagen y tipos). Opciones:
    - Opción A (rápida): con la lista inicial, mapear y para cada `url` hacer `getPokemon(id)` — **fetch paralelo** (pero cuidado con muchas peticiones); con 50 está aceptable.
    - Opción B (más elegante): usar la lista + realizar sólo las llamadas necesarias al render (lazy load) y cachearlas con React Query.
- Cada card muestra: **nombre**, **imagen** (usar `sprites.front_default` del detalle), **tipos** (etiquetas).

**Checklist / Acceptance:**

- Se muestran exactamente 50 Pokémon.
- Cada card tiene imagen, nombre y tipos.

### 6) Búsqueda en vivo (debounce + case-insensitive + partial matches)

- Implementa `SearchInput` que filtra la lista mientras se escribe.
- Requisitos: coincidencias parciales, insensible a mayúsculas/minúsculas. Si no hay resultados, mostrar mensaje “No se han encontrado pokémons”.
- Mejora: usar `useDebounce` (p. ej. 250–350ms) para UX y no filtrar en cada tecla.

**Implementación sugerida:**

- Mantén la lista base en memoria (50 elementos), filtra en el cliente por `name.includes(search.toLowerCase())`.

### 7) Filtro por tipo (scroll horizontal si muchos tipos)

- Obtén la lista de tipos con `GET /type`.
- Muestra botones/etiquetas con scroll horizontal (CSS: `overflow-x-auto; display:flex; gap:...`).
- Al seleccionar un tipo, filtra la lista por pokémons que contengan ese tipo.
- Añadir “All” y “Favoritos” (si implementas favoritos).

**Acceptance:**

- El filtro debe funcionar junto a la búsqueda (combinables).
- Si no hay coincidencias, mostrar mensaje adecuado.

### 8) Página de detalle del Pokémon

- Ruta: `/pokemon/:id` o `/pokemon/:name`.
- Mostrar:
    - Imagen principal: `sprites.front_default`.
    - Nombre, tipos (etiquetas).
    - Peso (`weight`) y altura (`height`).
    - Botón “Volver” que navegue a la lista (useHistory.back o router).
- Pre-carga: usa `prefetch` con React Query cuando el usuario pasa el ratón sobre una card (opcional).

**Acceptance:**

- Datos correctos y botón volver funcional.

### 9) Loading + manejo de errores

- Componente `Spinner` global y específico para botones/áreas pequeñas.
- Mostrar spinner mientras se carga la lista y el detalle.
- Mostrar error friendly si la API falla (y botón “Reintentar”).
- Manejar estados vacíos (sin resultados).

**Checklist:**

- Spinner visible en fetch inicial.
- Mensajes de error legibles y retry.

### 10) Favoritos (opcional — muy valorado)

- UI: star toggle en cada `PokemonCard` y en detalle.
- Estado: guardar en `localStorage` (e.g., clave `cc42-favorites`) y en Context + useEffect para persistencia.
- Filtro: opción “Sólo favoritos”.
- Asegura que favoritos persisten después de recargar.

**Acceptance:**

- Favoritos persistentes en `localStorage`.
- Filtro “favoritos” combina con búsqueda y tipos.

### 11) Tests (requerido en criterios)

- **Unit / UI tests** con **Jest + React Testing Library**:
    - Test List: muestra 50 pokemon (mock fetch).
    - Test Search: filtra por nombre (case-insensitive, parcial).
    - Test Filter: filtrar por tipo.
    - Test Detail: muestra imagen, peso y altura.
    - Test Favoritos: toggle y persistencia (mock localStorage).
- Opcional: E2E con **Playwright** o **Cypress** para flujo principal.

**Checklist:**

- Tests básicos pasando en CI.
- Incluir cómo ejecutar: `npm test` en README.

### 12) Calidad de código y flujo Git

- Branching: `main` (stable), `feat/<short-desc>`, `fix/<issue>`.
- Commits limpísimos: `feat: search input with debounce`, `test: add list filtering tests`.
- Usa `prettier` y `eslint` con reglas de equipo; opcional: `husky` + `lint-staged`.
- Commits pequeños y frecuentes (1 feature = 1 PR).

### 13) Documentación obligatoria

- `README.md` (obligatorio): nombre, stack, instrucciones para ejecutar, estructura del proyecto, cómo ejecutar tests, cómo desplegar.
- `ANALISI.md` (recomendado/valorado): arquitectura, decisiones técnicas (por qué React Query, por qué TypeScript), tradeoffs, mejoras futuras.

Incluye en `README` ejemplos de comandos (`npm install`, `npm run dev`, `npm run build`, `npm test`).

### 14) Deploy y entrega

- Deploy sencillo: Netlify, Vercel, GitHub Pages (Vercel recomendado para SPA).
- Push al repo, habilita CI (GitHub Actions) que corra tests y build.
- Entrega: link al repo y a la demo (en el correo) — según instrucciones del reto.

### 15) Polish opcional (alto impacto)

- Prefetch/detail caching para navegación instantánea.
- Lazy load imágenes y `loading="lazy"`.
- Animaciones suaves con `framer-motion` (hover en cards, transiciones).
- A11y: roles, `aria-*`, contraste, focus states, keyboard nav.
- PWA (service worker) para offline parcial.
- Lighthouse: busca >90 en performance/accessible/seo si puedes.

# **Checklist final antes de entregar**

- [x]  Repo público con commits significativos.
- [ ]  `README.md` con instrucciones completas.
- [ ]  `ANALISI.md` con arquitectura y decisiones.
- [ ]  App muestra 50 Pokémon con imagen, nombre y tipos.
- [ ]  Búsqueda en vivo (case-insensitive, partial).
- [ ]  Filtro por tipo (scroll horizontal si hay many).
- [ ]  Detalle con sprites.front_default, nombre, tipos, peso, altura, botón volver.
- [ ]  Spinner durante cargas; manejo de errores.
- [ ]  Tests básicos con `npm test`.
- [ ]  Favoritos guardados en localStorage (si implementado).
- [ ]  Deploy en Vercel/Netlify (opcional pero recomendado).
- [ ]  `package.json` con scripts claros: `dev`, `build`, `preview`, `test`, `lint`.

### Ejemplos útiles (snippets y comandos)

- Crearvite + tailwind (resumen):

```bash
npm create vite@latest mini-pokedex -- --template react-ts
cd mini-pokedex
npm install
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
# configurar tailwind en src/index.css
```

- React Query setup (main):

```tsx
// main.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
const queryClient = new QueryClient();
ReactDOM.createRoot(...).render(
<QueryClientProvider client={queryClient}>
<App/>
</QueryClientProvider>
)
```

### Consejos para disfrutar y aprender “muy pro”

- Haz **commits pequeños y descriptivos**; cada mañana traza una mini-misión (1–2 features).
- Usa **PRs** aunque trabajes solo; describe la intención y los tradeoffs.
- Escribe 2 tests antes de implementar una feature (TDD light) — aprenderás mucho.
- Explora el DOM con DevTools: inspecciona props, cache de React Query.
- Usa pairing o screenshare con un colega para 30′ cuando te atasques: acelera el aprendizaje.
- Documenta decisiones en `ANALISI.md` — eso te hará pensar como Senior.