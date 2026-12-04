---
icon: lucide/compass
title: 02. Explorer Dashboard API SPA (U04 a U08)
---

# 🚀 Práctica 02: Explorer Dashboard SPA — APIs REST, Mappers, Caché, Masonry y Scroll Infinito

!!! info "📋 Ficha Técnica de la Práctica"
    * **Unidades de Referencia:** Sección 04 (Bases), Sección 05 (Expandir Bases), Sección 06 (GifsApp: Componentes y Rutas), Sección 07 (Servicios, HTTP y Mappers) y Sección 08 (Scroll Infinito, Masonry, `viewChild` y Depuración).
    * **Modalidad:** Trabajo autónomo individual para portfolio profesional.
    * **Requisito Obligatorio:** Conexión real a una **API REST pública externa** mediante `HttpClient` con paginación y búsqueda por texto.
    * **Stack Tecnológico (Angular 22+):** Standalone Components zoneless, Lazy Loading (`loadComponent` + `export default`), Tailwind CSS v4, `@Service()`, `HttpClient`, RxJS (`map`, `tap`), Signals (`signal`, `computed`, `effect`), `toSignal()`, `viewChild()`, `input.required()`, `output()`, Control Flow nativo (`@for`, `@empty`, `@if`), `localStorage`.
    * **Manuales de Referencia:** [04. Plantillas](../manual/04-plantillas.md), [05. Signals](../manual/05-signals.md), [07. Comunicación](../manual/07-anidar-componentes.md), [09. Servicios](../manual/09-servicios.md), [10. Cliente HTTP y RxJS](../manual/10-http.md), [11. Angular Router](../manual/11-router.md) y [14. Queries del DOM (`viewChild`)](../manual/14-queries.md).

Esta segunda práctica integradora reúne todos los pilares de arquitectura frontend trabajados desde la Unidad 04 hasta la Unidad 08. Construirás una **SPA tipo Dashboard conectada a una API REST real** capaz de explorar un catálogo paginado mediante **Scroll Infinito y rejilla Masonry**, buscar elementos en tiempo real, cachear resultados en memoria y en `localStorage`, navegar mediante **rutas dinámicas** desde un historial lateral reactivo y **preservar la posición del scroll** entre pantallas.

---

## 🎯 Enfoque Pedagógico: Modelo Híbrido y Catálogo de APIs Verificadas

Al igual que en la Práctica 01, combinamos un **contrato técnico obligatorio** con **libertad temática guiada**:

1. **El Contrato Arquitectónico es Innegociable:** Layout Dashboard con rutas hijas *lazy-loaded*, descomposición Smart / Dumb, Patrón Mapper (*Anti-Corruption Layer*), caché de búsquedas, historial dinámico con `toSignal()`, layout Masonry con `computed()`, Scroll Infinito con `viewChild()` y bloqueo de concurrencia, y preservación del scroll.
2. **Elección de API Pública (100 % gratuitas, sin API Key y con CORS habilitado para `localhost:4200`):** Puedes elegir cualquiera de estas tres APIs verificadas o proponer otra API REST pública equivalente:

| Opción | API Pública | Endpoint Paginado (Scroll Infinito) | Endpoint de Búsqueda (Buscador + Historial) | Particularidad Didáctica |
| :--- | :--- | :--- | :--- | :--- |
| **Opción A *(Recomendada)***<br/>**Rick & Morty Explorer** | [Rick and Morty API](https://rickandmortyapi.com/documentation/#rest) | `GET https://rickandmortyapi.com/api/character?page=1` | `GET https://rickandmortyapi.com/api/character?name=rick` | 826 personajes (42 páginas). Respuesta uniforme `{ info, results }`. El campo `status` (`Alive`, `Dead`, `unknown`) es ideal para estilos dinámicos `[class.]`. |
| **Opción B**<br/>**Art Gallery Explorer** | [Art Institute of Chicago API](https://api.artic.edu/docs/) | `GET https://api.artic.edu/api/v1/artworks?page=1&limit=12&fields=id,title,artist_display,date_display,image_id` | `GET https://api.artic.edu/api/v1/artworks/search?q=monet&limit=12&fields=id,title,artist_display,date_display,image_id` | Cuadros con proporciones variadas ideales para lucir el **Layout Masonry**. URL de imagen: `https://www.artic.edu/iiif/2/{image_id}/full/600,/0/default.jpg` (filtrar los registros con `image_id !== null`). |
| **Opción C**<br/>**Dragon Ball Explorer** | [Dragon Ball API](https://web.dragonball-api.com/documentation) | `GET https://dragonball-api.com/api/characters?page=1&limit=12` | `GET https://dragonball-api.com/api/characters?name=Goku` | Reto extra en el servicio/mapper: el listado paginado devuelve `{ items: [...] }`, mientras que la búsqueda devuelve un array plano `[...]`. |
| **Opción D**<br/>**API Libre** | Cualquier API REST pública | Endpoint con `page` u `offset` | Endpoint de filtro por texto | Debe devolver imágenes, admitir paginación/búsqueda y funcionar desde `http://localhost:4200` sin errores de CORS. |

---

## 📦 Contrato de Datos Universal (`ExplorerItem`)

Independientemente de la API elegida, **ningún componente visual puede depender del JSON externo de la API**. Toda respuesta debe pasar obligatoriamente por una clase **Mapper** que la transforme a esta interfaz de dominio en `src/app/explorer/interfaces/explorer-item.interface.ts`:

```typescript title="src/app/explorer/interfaces/explorer-item.interface.ts"
export interface ExplorerItem {
  id: string;
  title: string;      // Nombre del personaje u obra
  subtitle: string;   // Especie, autor o raza
  imageUrl: string;   // URL completa de la imagen
  badgeText: string;  // Estado, fecha o afiliación (ej. 'Alive', '1899', 'Saiyan')
  isHighlighted: boolean; // Regla booleana para estilos dinámicos [class.] (ej. status === 'Alive')
}
```

### Equivalencia de Mapeo Sugerida

| Propiedad de `ExplorerItem` | Opción A (Rick & Morty) | Opción B (Art Institute of Chicago) | Opción C (Dragon Ball API) |
| :--- | :--- | :--- | :--- |
| `id` | `String(dto.id)` | `String(dto.id)` | `String(dto.id)` |
| `title` | `dto.name` | `dto.title` | `dto.name` |
| `subtitle` | `` `${dto.species} · ${dto.origin.name}` `` | `dto.artist_display \|\| 'Autor desconocido'` | `` `${dto.race} · ${dto.affiliation}` `` |
| `imageUrl` | `dto.image` | `` `https://www.artic.edu/iiif/2/${dto.image_id}/full/600,/0/default.jpg` `` | `dto.image` |
| `badgeText` | `dto.status` (`Alive` / `Dead` / `unknown`) | `dto.date_display \|\| 'Sin fecha'` | `dto.ki` |
| `isHighlighted` | `dto.status === 'Alive'` | `Boolean(dto.image_id)` | `dto.race === 'Saiyan'` |

---

## 🖼️ Wireframe Visual y Arquitectura de Carpetas

Observa cómo encajan el layout de dos columnas (`DashboardPage`), el menú lateral reactivo con historial, las tres vistas hijas *lazy-loaded* dentro del `<router-outlet />`, la reutilización del componente Dumb `<app-media-grid />` y los dos servicios Singleton (`ExplorerService` y `ScrollStateService`):

![Wireframe visual de Práctica 02: Explorer Dashboard SPA con API REST, Scroll Infinito y Masonry](../assets/practica-02-explorer-wireframe.svg)

### Estructura de Carpetas Recomendada

```text
src/
├── environments/
│   ├── environment.ts
│   └── environment.development.ts
└── app/
    ├── shared/
    │   └── services/
    │       └── scroll-state.service.ts       # Preservación del scrollTop (U08)
    ├── explorer/
    │   ├── components/
    │   │   ├── side-menu/
    │   │   │   ├── side-menu.ts              # Contenedor lateral (U06)
    │   │   │   ├── side-menu-header/         # Logo, título y versión desde environments
    │   │   │   └── side-menu-options/        # Menú estático + historial reactivo (U07)
    │   │   ├── media-grid/                   # Cuadrícula reutilizable (Dumb · input.required)
    │   │   └── media-card/                   # Tarjeta individual (Dumb · input.required)
    │   ├── interfaces/
    │   │   ├── api-response.interface.ts     # DTO externo (generado con QuickType)
    │   │   ├── explorer-item.interface.ts    # Entidad limpia de dominio
    │   │   └── menu-option.interface.ts      # Contrato de opciones del menú lateral
    │   ├── mappers/
    │   │   └── catalog.mapper.ts             # Anti-Corruption Layer (U07)
    │   ├── pages/
    │   │   ├── dashboard-page/               # Layout principal con <router-outlet />
    │   │   ├── explore-page/                 # Rejilla Masonry + viewChild + Scroll Infinito (U08)
    │   │   ├── search-page/                  # Buscador + reutilización de MediaGrid (U07)
    │   │   └── history-page/                 # Ruta dinámica :query con toSignal() (U07)
    │   └── services/
    │       └── explorer.service.ts           # HttpClient, paginación, bloqueo, caché y effect()
    ├── app.config.ts
    └── app.routes.ts
```

---

## 🛠️ Especificaciones Técnicas por Fases (Unidades 04 a 08)

### Fase 1: Proyecto Base, Tailwind CSS, `environments` y Rutas Hijas *Lazy-Loaded* (U04 + U06)

1. **Creación del proyecto y estilos:**
    * Genera un proyecto Angular 22 standalone sin SSR (`ng new explorer-dashboard --style=css --ssr=false`).
    * Instala y configura **Tailwind CSS v4** (y opcionalmente FontAwesome vía CDN en `index.html` o iconos SVG de Iconify).
2. **Variables de entorno y *Path Aliases*:**
    * Ejecuta `ng g environments` y define en ambos archivos de entorno: el nombre de la aplicación (`appTitle`), un subtítulo/versión (`appSubtitle`) y la URL base de la API elegida (`apiBaseUrl`).
    * Configura en `tsconfig.json` el alias **`@environments/*`** apuntando a `src/environments/*` para realizar importaciones limpias sin rutas relativas largas (`../../../`).
3. **Configuración de rutas con *Lazy Loading* y rutas hijas (`app.routes.ts`):**
    * Ruta padre `'dashboard'` cargada con `loadComponent` (`export default class DashboardPage`) y su array `children`:
        * `'explore'` → `ExplorePage` (catálogo paginado con Masonry y Scroll Infinito).
        * `'search'` → `SearchPage` (buscador por texto).
        * `'history/:query'` → `HistoryPage` (ruta dinámica para recuperar búsquedas del historial).
        * `'**'` dentro de `children` → redirección a `'explore'`.
    * Ruta comodín raíz `'**'` → redirección a `'dashboard'`.

---

### Fase 2: Layout Dashboard, Menú Lateral Modular y Componentes Presentacionales *Dumb* (U05 + U06)

1. **Layout de 2 columnas (`DashboardPage`):**
    * Maqueta un contenedor con una **barra lateral fija a la izquierda** (`<app-side-menu />`) y un **área de contenido principal a la derecha** que aloje `<router-outlet />`.
2. **Descomposición del Menú Lateral (`SideMenu`):**
    * **`SideMenuHeader`:** lee `appTitle` y `appSubtitle` desde `@environments/environment` (sin textos hardcodeados) y aplica un pipe nativo de Angular (por ejemplo, `UpperCasePipe` o `TitleCasePipe`) al título.
    * **`SideMenuOptions`:** define un array tipado `menuOptions: MenuOption[]` (`icon`, `label`, `subLabel`, `route`) para las opciones principales (**Explorar** y **Buscador**), renderizado con `@for (...; track item.route)`, `routerLink` y `routerLinkActive` (resaltando el enlace activo).
3. **Componentes Presentacionales Reutilizables (*Dumb*):**
    * **`MediaCard` (`app-media-card`):** recibe `item = input.required<ExplorerItem>()`. Muestra la imagen (`object-cover`), el título, el subtítulo y una etiqueta con **`badgeText`**, aplicando **estilos condicionales con `[class.nombre-clase]="item().isHighlighted"`** (por ejemplo, verde si está destacado/vivo, rojo o gris en caso contrario).
    * **`MediaGrid` (`app-media-grid`):** recibe `items = input.required<ExplorerItem[]>()` y renderiza una cuadrícula responsiva con Tailwind usando **`@for (item of items(); track item.id)`** y un bloque **`@empty`** con un mensaje amigable cuando no hay resultados.
    * **Regla Smart / Dumb:** ni `MediaCard` ni `MediaGrid` pueden importar ni inyectar ningún servicio.

---

### Fase 3: Capa de Datos HTTP, QuickType y Patrón Mapper (U07)

1. **Tipado del DTO Externo:**
    * Prueba la API elegida en Postman o el navegador, copia un JSON real de respuesta y genera las interfaces externas en `api-response.interface.ts` (puedes usar QuickType).
2. **Patrón Mapper (`CatalogMapper`):**
    * Implementa `CatalogMapper` en `src/app/explorer/mappers/catalog.mapper.ts` con dos métodos estáticos puros:
        * `mapApiItemToExplorerItem(dto): ExplorerItem`
        * `mapApiItemsToExplorerItemArray(dtos): ExplorerItem[]`
    * *(Si eliges la Opción B — Art Institute of Chicago —, filtra previamente los elementos sin `image_id` para evitar imágenes rotas).*
3. **Servicio Singleton (`ExplorerService`):**
    * Decora `ExplorerService` con **`@Service()`** (estándar Angular 22; también válido `@Injectable({ providedIn: 'root' })`) e inyecta `HttpClient` con `inject(HttpClient)`.
    * Define las señales reactivas del catálogo:
        * `catalogItems = signal<ExplorerItem[]>([])`
        * `isLoading = signal(false)`
        * `currentPage = signal(1)`
        * `hasMorePages = signal(true)`
    * Implementa `loadNextPage()`:
        * **Disparo inicial automático:** invócalo en el `constructor()` del servicio para que al entrar en `/dashboard/explore` se cargue la página 1 una única vez (aprovechando la naturaleza Singleton del servicio para no repetir peticiones al cambiar de ruta).
        * **Transformación con RxJS:** usa `.pipe(map(...))` llamando a `CatalogMapper` y actualiza `catalogItems` de forma **estrictamente inmutable**: `.update((current) => [...current, ...newItems])`.

---

### Fase 4: Buscador, Caché en Memoria, Historial Reactivo, Ruta Dinámica y `localStorage` (U05 + U07)

1. **Caché de Búsquedas y Persistencia en `ExplorerService`:**
    * Define la señal de caché asociativa: `searchHistory = signal<Record<string, ExplorerItem[]>>(loadHistoryFromLocalStorage())`.
    * Crea fuera de la clase la función defensiva **`loadHistoryFromLocalStorage()`** (con `try / catch`) para recuperar la clave `'explorer_history'` de `localStorage` devolviendo `{}` si no existe o falla el parseo.
    * Declara un **`effect()`** en el servicio que guarde automáticamente `JSON.stringify(this.searchHistory())` en `localStorage` ante cualquier modificación de `searchHistory`.
    * Expón la señal computada **`searchHistoryKeys = computed(() => Object.keys(this.searchHistory()))`**.
    * Implementa **`searchItems(query: string): Observable<ExplorerItem[]>`**:
        * Normaliza el término (`query.toLowerCase().trim()`).
        * Si la clave **ya existe en `searchHistory()`**, puedes devolver los datos cacheados directamente (o en caso de *cache miss*, hacer la petición HTTP con `.pipe(map(...), tap((items) => ...))` guardando el resultado en `searchHistory` con propiedad computada inmutable `{ ...history, [cleanQuery]: items }`).
        * Controla de forma segura el caso de «0 resultados» (por ejemplo, Rick and Morty API devuelve HTTP `404` cuando ningún personaje coincide con `?name=xyz`: asegúrate de que la app no se rompa y muestre el estado vacío).
    * Implementa **`getHistoryItems(query: string): ExplorerItem[]`** devolviendo `this.searchHistory()[query] ?? []`.
2. **Vista de Buscador (`SearchPage` — `/dashboard/search`):**
    * Caja de texto con referencia local **`#txtSearch`** que dispare `onSearch(txtSearch.value)` al pulsar ++enter++ (`(keyup.enter)`) y/o al pulsar un botón **Buscar**.
    * Almacena los resultados en una señal local `items = signal<ExplorerItem[]>([])` y los muestra reutilizando **`<app-media-grid [items]="items()" />`**.
3. **Menú Lateral Reactivo (`SideMenuOptions`):**
    * Inyecta `ExplorerService` en `SideMenuOptions` y añade un segundo bloque **`@for (key of explorerService.searchHistoryKeys(); track key)`** debajo del menú principal.
    * Cada enlace debe apuntar dinámicamente a **`[routerLink]="['/dashboard/history', key]"`** con `routerLinkActive`.
4. **Vista de Historial Dinámico (`HistoryPage` — `/dashboard/history/:query`):**
    * Inyecta `ActivatedRoute` y convierte el parámetro `:query` en una señal reactiva mediante **`toSignal(inject(ActivatedRoute).params.pipe(map((params) => params['query'] ?? '')))`**.
    * Calcula los resultados con **`itemsByKey = computed(() => this.explorerService.getHistoryItems(this.query()))`**.
    * Muestra el título del término buscado (formateado con `TitleCasePipe`) y reutiliza **`<app-media-grid [items]="itemsByKey()" />`**.

---

### Fase 5: Layout Masonry, `viewChild()`, Scroll Infinito con Bloqueo y Preservación del Scroll (U08)

1. **Matriz Computada para Layout Masonry (`ExplorerService`):**
    * Añade una señal computada **`catalogGroups = computed<ExplorerItem[][]>(...)`** que agrupe `catalogItems()` en sub-arrays de **3 elementos** (grupos de 3 tarjetas por columna).
2. **Rejilla Masonry y Contenedor con Scroll Propio (`ExplorePage`):**
    * Envuelve la rejilla en un contenedor `div` con **`class="h-screen overflow-y-scroll grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-4 pt-5 px-4"`**, referencia local **`#groupDiv`** y evento **`(scroll)="onScroll()"`**.
    * Renderiza el doble `@for` (externo por cada `group` de `catalogGroups()`, interno por cada `item` del grupo) reutilizando `<app-media-card [item]="item" />`.
    * Muestra un indicador visual de carga (`@if (explorerService.isLoading())`) al pie mientras se descarga la siguiente página.
3. **Detección Matemática del Umbral de Scroll Infinito (`viewChild()`):**
    * Captura la referencia al contenedor mediante **`scrollDivRef = viewChild<ElementRef<HTMLDivElement>>('groupDiv')`**.
    * En `onScroll()`, aplica *Early Return* si `!scrollDiv` y evalúa la fórmula:
        ```text
        isAtBottom = scrollTop + clientHeight + 300 >= scrollHeight
        ```
    * Cuando `isAtBottom` sea `true`, invoca `this.explorerService.loadNextPage()`.
4. **Bloqueo de Concurrencia y Límite de Paginación (`ExplorerService.loadNextPage()`):**
    * Al inicio del método, aplica un **doble bloqueo preventivo**: si `this.isLoading()` es `true` o `!this.hasMorePages()`, retorna inmediatamente (`return;`).
    * Activa `isLoading.set(true)`, realiza el `GET` con `this.currentPage()`, acumula los resultados de forma inmutable, incrementa `this.currentPage.update((p) => p + 1)`, comprueba si quedan más páginas (`hasMorePages`) y desactiva `isLoading.set(false)` al terminar.
5. **Preservación de la Posición del Scroll (`ScrollStateService` + `AfterViewInit`):**
    * Crea `src/app/shared/services/scroll-state.service.ts` con `@Service()` y la señal `exploreScrollState = signal(0)`.
    * En `ExplorePage.onScroll()`, guarda el valor actual de `scrollTop` en `scrollStateService.exploreScrollState.set(scrollTop)`.
    * Implementa **`AfterViewInit`** en `ExplorePage` (`ngAfterViewInit()`) para restaurar `scrollDiv.scrollTop = this.scrollStateService.exploreScrollState()` automáticamente al volver desde `/search` o `/history/:query`.

---

### Fase 6: Retos Bonus Pro *(Opcionales — Para optar a Matrícula / 10+)*

* **Bonus 1 — Limpiar historial:** añade un botón discreto en `SideMenuOptions` para vaciar el historial de búsquedas (actualizando la señal y, por efecto reactivo, `localStorage`).
* **Bonus 2 — Selección con `output()`:** añade un botón *«Ver detalle»* en `MediaCard` que emita el `ExplorerItem` seleccionado hacia el padre mediante **`output<ExplorerItem>()`** para abrir un modal ligero con la información ampliada del elemento.
* **Bonus 3 — Preparación para producción:** configura `HashLocationStrategy` en `app.config.ts` y verifica que `ng build` genera el bundle de producción sin errores ni advertencias.

---

## 🧪 Checklist de Validación y Depuración (8 Pruebas Obligatorias)

Antes de entregar tu práctica, abre las herramientas de desarrollo (++f12++) y verifica estas **8 pruebas**:

- [ ] **Prueba 1 (Lazy Loading y Rutas Hijas):** En la pestaña **Network** de DevTools, al navegar entre `/dashboard/explore`, `/dashboard/search` y `/dashboard/history/...`, los chunks se cargan bajo demanda sin recargar la página completa y el enlace activo del menú lateral se ilumina correctamente.
- [ ] **Prueba 2 (Patrón Mapper):** Inspecciona `MediaGrid` y `MediaCard`; ninguno debe importar `api-response.interface.ts` ni usar nombres de campos crudos de la API externa.
- [ ] **Prueba 3 (Scroll Infinito + Concurrencia):** Baja rápidamente hasta el final de `/dashboard/explore` con la pestaña **Network** abierta. Debe dispararse **una sola petición HTTP por página** (`?page=2`, `?page=3`...), nunca varias simultáneas para la misma página ni elementos duplicados.
- [ ] **Prueba 4 (Preservación del Scroll):** Haz scroll hacia abajo en `/dashboard/explore` (por ejemplo hasta la página 3), navega a **Buscador** y vuelve a **Explorar**. El contenedor debe restaurar automáticamente tu posición exacta de scroll sin volver arriba del todo ni repetir las peticiones de las páginas ya cargadas.
- [ ] **Prueba 5 (Historial Reactivo y Rutas Dinámicas):** Realiza 3 búsquedas distintas en **Buscador**. Las 3 claves deben aparecer al instante en el menú lateral. Al hacer clic en cualquiera de ellas, la URL cambia a `/dashboard/history/<termino>` y los resultados se muestran al instante **con 0 peticiones HTTP nuevas**.
- [ ] **Prueba 6 (Persistencia en `localStorage`):** Pulsa ++f5++ y comprueba en DevTools → **Application → Local Storage** que la clave `'explorer_history'` conserva tus búsquedas y el menú lateral reaparece hidratado.
- [ ] **Prueba 7 (Estado Vacío y Búsqueda sin Resultados):** Busca un término inexistente (ej. `"zzzzz99999"`). La aplicación no debe romperse ni dejar la consola en rojo; debe mostrarse el bloque `@empty` de `MediaGrid`.
- [ ] **Prueba 8 (Angular DevTools y Consola Limpia):** Inspecciona el árbol de componentes con **Angular DevTools** verificando la jerarquía Smart / Dumb y asegúrate de que la consola (++f12++) está libre de errores y advertencias.

---

## 📊 Rúbrica de Calificación (Escala 0 a 10)

| Criterio Evaluado | Puntuación | Estándar de Calidad Esperado |
| :--- | :---: | :--- |
| **Layout SPA, Rutas Hijas y Lazy Loading (U04 + U06)** | **1.5 pts** | Dashboard 2 columnas con Tailwind CSS, `children` con `loadComponent`, `environments` + alias `@environments/*` y comodín `**`. |
| **Descomposición Smart / Dumb y Control Flow (U05 + U06)** | **1.5 pts** | `SideMenu` modular, `MediaGrid` y `MediaCard` desacoplados con `input.required()`, `@for`/`track`/`@empty`, `@if` y `[class.]`. |
| **Consumo HTTP, DTO y Patrón Mapper (U07)** | **2.0 pts** | `HttpClient` en `@Service()`, DTO tipado externo, `CatalogMapper` puro hacia `ExplorerItem` y manejo limpio de errores / 0 resultados. |
| **Buscador, Caché, Historial Dinámico y `toSignal()` (U07)** | **2.0 pts** | `Record<string, ExplorerItem[]>`, `tap()`, `searchHistoryKeys` computada, ruta `/history/:query` reactiva con `toSignal()` y persistencia en `localStorage` con `effect()`. |
| **Layout Masonry, `viewChild()` y Scroll Infinito (U08)** | **2.0 pts** | Matriz computada `ExplorerItem[][]` en grupos de 3, `viewChild('groupDiv')`, fórmula de umbral, paginación incremental y bloqueo de concurrencia (`isLoading` + `hasMorePages`). |
| **Preservación de Scroll, Clean Code y Bonus (U08)** | **1.0 pt** | `ScrollStateService` + `AfterViewInit` restaurando `scrollTop`, inmutabilidad estricta, consola limpia y realización opcional de los retos Bonus. |
