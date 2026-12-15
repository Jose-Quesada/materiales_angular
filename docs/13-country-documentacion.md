---
icon: lucide/book-open-text
title: 13. CountryApp - Documentación con Compodoc
---

# Sección 13: CountryApp — Documentación Técnica con JSDoc y Compodoc

Cuando un proyecto crece o pasa a manos de otro equipo (o de tu «yo» dentro de seis meses), leer archivo por archivo para averiguar qué hace un servicio, qué formato espera un componente *Dumb* o qué rutas existen resulta lento y propenso a errores.

En esta unidad aprenderás a **documentar profesionalmente `CountryApp`** combinando comentarios estándar **JSDoc / TSDoc** en el código TypeScript con **Compodoc**, la herramienta de referencia en Angular para generar automáticamente un portal web navegable con toda la arquitectura, APIs, rutas y cobertura documental del proyecto.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `country-app` (Documentación de código, arquitectura y portal estático).
* **Herramientas:** Comentarios **JSDoc / TSDoc** (`/** ... */`), **Compodoc** (`@compodoc/compodoc`) y scripts de `npm`.
* **Objetivos de aprendizaje:**
  1. Distinguir entre comentarios de implementación (`//`) y documentación de contrato público (`/** ... */`).
  2. Dominar las etiquetas esenciales de JSDoc/TSDoc (`@param`, `@returns`, `@example`, `@remarks`, `@see`, `@deprecated`).
  3. Instalar, configurar y ejecutar **Compodoc** sobre un proyecto Angular Standalone con Signals sin incluir archivos de test ni subir ficheros autogenerados a Git.
  4. Documentar correctamente interfaces, mappers, servicios HTTP con caché, páginas *Smart* y componentes *Dumb* (`input()`, `input.required()`, `output()`).
  5. Auditar el proyecto mediante el **porcentaje de cobertura documental** (`--coverageTest`), el **árbol de rutas** y el **grafo de dependencias**.

``` mermaid
flowchart LR
    subgraph Entradas ["1. Fuentes del Proyecto"]
        TS["<b>Código TypeScript + JSDoc</b><br/><code>/** ... */</code> en interfaces,<br/>mappers, servicios y componentes"]
        MD["<b>README.md y Guías</b><br/>Puesta en marcha, API Key<br/>y arquitectura Smart/Dumb"]
    end

    subgraph Motor ["2. Compodoc (tsconfig.app.json)"]
        C["<b>Parser Angular</b><br/>Analiza @Component, @Service,<br/>input(), output() y Routes"]
    end

    subgraph Salida ["3. Portal Web Estático (/documentation)"]
        W1["<b>API y Cobertura %</b><br/>Tablas de Inputs, Outputs y Métodos"]
        W2["<b>Diagramas Interactivos</b><br/>Árbol de rutas y grafo de dependencias"]
    end

    Entradas ==> Motor ==> Salida
```

---

## 1. Fundamentos: Comentarios `//` frente a JSDoc / TSDoc (`/** ... */`)

No todo comentario sirve para documentar un proyecto. En TypeScript y Angular diferenciamos dos tipos muy claros:

| Tipo de comentario | Sintaxis | Destinatario | Para qué se usa |
| :--- | :--- | :--- | :--- |
| **Comentario de implementación** | `// ...` o `/* ... */` | Quien lee el código por dentro | Explicar **por qué** se toma una decisión no obvia o un detalle interno (por ejemplo, `// v5 pagina a 25 por defecto; 100 es el máximo gratuito`). |
| **Documentación JSDoc / TSDoc** | `/** ... */` (doble asterisco) | Quien **consume** la clase, método o componente | Describir **qué hace**, qué parámetros espera, qué devuelve y ejemplos de uso. Lo lee **VS Code** (al pasar el ratón) y **Compodoc**. |

!!! warning "Regla de oro: documenta el contrato y el contexto, no lo obvio"
    Escribir `/** Nombre del país */ name: string;` no aporta información útil porque el nombre de la propiedad ya lo dice todo.  
    En cambio, escribir:
    ```typescript
    /** Nombre común del país traducido al español ('spa'), o en inglés si no existe traducción. */
    name: string;
    ```
    aclara una regla de negocio real que evita malentendidos a quien use `Country`.

### 1.1. Etiquetas JSDoc / TSDoc más útiles en Angular

Aunque JSDoc tiene decenas de etiquetas, en proyectos Angular modernos con TypeScript tipado nos centraremos en estas **6 etiquetas** (observa que **no hace falta repetir los tipos** como `{string}` dentro de `@param`, porque TypeScript ya los aporta):

* **Descripción inicial (sin etiqueta):** primera frase clara en presente o infinitivo sobre qué hace la clase, propiedad o método.
* **`@param nombre Descripción`:** explica qué espera cada parámetro, formato o restricciones (p. ej. si admite espacios o se normaliza a minúsculas).
* **`@returns Descripción`:** indica qué devuelve el método o qué emite el `Observable` resultante.
* **`@example`:** bloque de código corto mostrando cómo se invoca el método o cómo se usa el componente en HTML.
* **`@see Referencia`:** enlaza con otra clase, método o documento relacionado (p. ej. `@see CountryMapper`).
* **`@deprecated Motivo`:** marca un método o propiedad antigua avisando al editor (aparece tachado en VS Code) para que no se siga usando.

---

## 2. Instalación y Configuración de Compodoc en `CountryApp`

### 2.1. Instalación y scripts en `package.json`

Instalamos `@compodoc/compodoc` como dependencia de desarrollo en la raíz de `country-app`:

```bash
npm install -D @compodoc/compodoc
```

A continuación añadimos tres scripts cómodos en `package.json`:

```json title="package.json (sección scripts)" hl_lines="6-8"
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test",
    "docs:build": "compodoc -p tsconfig.app.json",
    "docs:serve": "compodoc -p tsconfig.app.json -s -o",
    "docs:check": "compodoc -p tsconfig.app.json --coverageTest 75"
  },
```

* **`-p tsconfig.app.json`:** **muy importante**. Le indica a Compodoc que use la configuración de compilación de la aplicación, **excluyendo** los archivos `.spec.ts` de testing.
* **`-s -o`:** levanta un servidor web local (por defecto en `http://127.0.0.1:8080`) y abre el navegador automáticamente.
* **`--coverageTest 75`:** comprueba que al menos el **75 %** del código público esté documentado; si está por debajo, devuelve un error en consola (muy útil en entregas o pipelines de CI).

### 2.2. Configuración limpia con `.compodocrc.json` y `.gitignore`

Para no escribir decenas de flags en `package.json`, podemos crear un archivo `.compodocrc.json` en la raíz del proyecto:

```json title=".compodocrc.json"
{
  "tsconfig": "tsconfig.app.json",
  "output": "documentation",
  "language": "es-ES",
  "theme": "material",
  "name": "CountryApp — Documentación Técnica",
  "disablePrivate": true,
  "disableInternal": true,
  "includes": "docs",
  "includesName": "Guías del Proyecto"
}
```

Y en **`.gitignore`** añadimos la carpeta de salida para no subir al repositorio los miles de archivos HTML generados:

```gitignore title=".gitignore"
# Documentación autogenerada por Compodoc
/documentation
```

!!! info "💡 Nota sobre Angular 22 y `compodocx`"
    `@compodoc/compodoc` soporta componentes Standalone, `input()`, `input.required()`, `output()`, `model()` y rutas modernas. Si en algún proyecto futuro utilizas primitivas experimentales muy recientes (como `linkedSignal()` o `resource()`) y ves que no aparecen clasificadas como esperas, puedes probar también su alternativa comunitaria **`compodocx`**, pensada específicamente para Angular moderno sin módulos.

---

## 3. Documentando `CountryApp` Paso a Paso

Vamos a recorrer las cuatro capas reales de `CountryApp` viendo primero un ejemplo completo y practicando después con las tareas.

### 3.1. Interfaces y Tipos (`Country` y `Region`)

En las interfaces de dominio documentamos **qué representa la entidad** y **cada propiedad que tenga reglas especiales** (unidades, separadores, origen de la traducción).

```typescript title="src/app/country/interfaces/country.interface.ts"
/**
 * Modelo de dominio limpio que representa un país dentro de CountryApp.
 *
 * Desacopla las vistas y componentes de la estructura externa de
 * REST Countries API v5 mediante {@link CountryMapper}.
 */
export interface Country {
  /** Código ISO 3166-1 alpha-2 en mayúsculas (p. ej. `"ES"`, `"MX"`). */
  cca2: string;

  /** Emoji Unicode de la bandera del país (p. ej. `"🇪🇸"`). */
  flag: string;

  /** URL pública de la imagen vectorial SVG de la bandera. */
  flagSvg: string;

  /** Nombre común traducido al español (`spa`), o en inglés si no existe traducción. */
  name: string;

  /**
   * Capital o capitales oficiales separadas por coma.
   * Toma el valor `"Sin capital"` cuando el territorio no tiene capital asignada.
   */
  capital: string;

  /** Población total registrada del país (en habitantes). */
  population: number;

  /** Continente o región geográfica principal (p. ej. `"Europe"`). */
  region: string;

  /** Subregión geográfica detallada (p. ej. `"Southern Europe"`). */
  subRegion: string;
}
```

---

### 📝 Tarea 1: Documentar el tipo `Region` y la respuesta de `CountryCapital`

1. Abre `src/app/country/interfaces/region.type.ts` y añade documentación JSDoc explicando qué representa el tipo unión `Region` y qué valores admite.
2. Abre `src/app/country/interfaces/rest-countries.interface.ts` y documenta al menos las interfaces `RESTCountriesV5Response` (explicando que v5 envuelve los resultados en `data.objects`) y `CountryCapital` (explicando por qué v5 devuelve objetos en lugar de strings sueltos).

??? success "Solución Tarea 1 (desplegar para comprobar)"
    ```typescript title="src/app/country/interfaces/region.type.ts"
    /**
     * Regiones geográficas válidas admitidas por la vista de búsqueda por región
     * y por el endpoint `/region/{region}` de REST Countries v5.
     */
    export type Region =
      | 'Africa'
      | 'Americas'
      | 'Asia'
      | 'Europe'
      | 'Oceania'
      | 'Antarctic';
    ```

    ```typescript title="src/app/country/interfaces/rest-countries.interface.ts (fragmento)"
    /**
     * Envoltorio estándar de las respuestas exitosas en REST Countries API v5.
     * Todos los listados de países llegan dentro de `data.objects`.
     */
    export interface RESTCountriesV5Response {
      /** Contenedor principal con los objetos devueltos y metadatos de paginación. */
      data: ResponseData;
    }

    /**
     * Representa una capital oficial de un país en REST Countries v5.
     * Se modela como objeto porque la API puede incluir coordenadas y rol institucional.
     */
    export interface CountryCapital {
      /** Nombre oficial de la capital. */
      name: string;
    }
    ```

---

### 3.2. Mappers y Funciones Puras (`CountryMapper`)

En clases de transformación estática conviene documentar el **propósito arquitectónico** de la clase y añadir `@param`, `@returns` y `@example` en sus métodos públicos.

```typescript title="src/app/country/mappers/country.mapper.ts"
import type { Country } from '../interfaces/country.interface';
import type { RESTCountry } from '../interfaces/rest-countries.interface';

/**
 * Capa anticorrupción encargada de transformar los DTO externos de
 * REST Countries API v5 (`RESTCountry`) al modelo de dominio (`Country`).
 */
export class CountryMapper {
  /**
   * Convierte un único objeto de país procedente de la API v5 en una entidad `Country`.
   *
   * Prioriza la traducción al español (`spa`) para el nombre y concatena
   * múltiples capitales separadas por coma cuando existen.
   *
   * @param restCountry Objeto sin transformar devuelto dentro de `resp.data.objects`.
   * @returns Entidad `Country` lista para ser consumida por servicios y componentes.
   *
   * @example
   * ```ts
   * const country = CountryMapper.mapRestCountryToCountry(apiItem);
   * ```
   */
  static mapRestCountryToCountry(restCountry: RESTCountry): Country {
    return {
      cca2: restCountry.codes.alpha_2,
      flag: restCountry.flag.emoji,
      flagSvg: restCountry.flag.url_svg,
      name:
        restCountry.names.translations?.['spa']?.common ??
        restCountry.names.common,
      capital:
        restCountry.capitals?.map((capital) => capital.name).join(', ') ||
        'Sin capital',
      population: restCountry.population,
      region: restCountry.region,
      subRegion: restCountry.subregion,
    };
  }
```

---

### 📝 Tarea 2: Documentar `mapRestCountryArrayToCountryArray` y `validateQueryParam`

1. Añade el bloque JSDoc completo (`@param`, `@returns` y descripción) al método estático `mapRestCountryArrayToCountryArray` en `src/app/country/mappers/country.mapper.ts`.
2. Añade el bloque JSDoc a la función exportada `validateQueryParam(queryParam: string): Region` en `src/app/country/pages/by-region-page/by-region-page.ts`, dejando claro qué devuelve cuando el parámetro de la URL no es válido.

??? success "Solución Tarea 2 (desplegar para comprobar)"
    ```typescript title="src/app/country/mappers/country.mapper.ts"
      /**
       * Transforma una colección completa de países externos en un array de entidades `Country`.
       *
       * @param restCountries Array de objetos `RESTCountry` devuelto por REST Countries v5.
       * @returns Nuevo array con las entidades `Country` normalizadas.
       */
      static mapRestCountryArrayToCountryArray(
        restCountries: RESTCountry[]
      ): Country[] {
        return restCountries.map((restCountry) =>
          CountryMapper.mapRestCountryToCountry(restCountry)
        );
      }
    ```

    ```typescript title="src/app/country/pages/by-region-page/by-region-page.ts"
    /**
     * Valida y normaliza en tiempo de ejecución el parámetro `region` recibido por query string.
     *
     * Evita peticiones HTTP inválidas si el usuario manipula manualmente la URL.
     *
     * @param queryParam Valor crudo leído de `ActivatedRoute.snapshot.queryParamMap`.
     * @returns Una `Region` válida; si no coincide con ninguna, devuelve `'Americas'`.
     */
    export function validateQueryParam(queryParam: string): Region {
      // ...
    }
    ```

---

### 3.3. Servicios HTTP y Caché (`CountryService`)

En los servicios es fundamental documentar:
* **Cómo funciona la caché** (si la petición se evita al repetir búsqueda).
* **Qué endpoint y parámetros** utiliza.
* **Qué ocurre en caso de error** (transformación mediante `catchError` + `throwError`).

```typescript title="src/app/country/services/country.service.ts (ejemplo guiado)"
/**
 * Servicio global encargado de comunicarse con REST Countries API v5
 * y gestionar la caché en memoria por tipo de búsqueda.
 */
@Service()
export class CountryService {
  private http = inject(HttpClient);

  /** Cabeceras comunes de autenticación Bearer para todos los endpoints v5. */
  private headers = new HttpHeaders({
    Authorization: `Bearer ${environment.restCountriesApiKey}`,
  });

  /** Caché en memoria indexada por término de capital normalizado en minúsculas. */
  private queryCacheCapital = new Map<string, Country[]>();

  /**
   * Busca países cuya capital coincida parcial o totalmente con `query`.
   *
   * Normaliza el término a minúsculas sin espacios laterales y comprueba primero
   * `queryCacheCapital` para evitar peticiones HTTP repetidas.
   *
   * @param query Texto introducido por el usuario (p. ej. `"Madrid"`).
   * @returns Observable que emite el array de países mapeados o un `Error` legible si falla la API.
   */
  searchByCapital(query: string): Observable<Country[]> {
    // ...
  }
```

---

### 📝 Tarea 3: Documentar el resto de métodos de `CountryService`

Documenta con JSDoc los otros tres métodos públicos de `src/app/country/services/country.service.ts`:

1. `searchByCountry(query: string): Observable<Country[]>`
2. `searchByRegion(region: Region): Observable<Country[]>` *(menciona el parámetro `limit: 100` y el uso de `queryCacheRegion`)*.
3. `searchCountryByAlphaCode(code: string): Observable<Country | undefined>` *(indica que consulta `/codes.alpha_2/{code}` y devuelve el primer país o `undefined`)*.

??? success "Solución Tarea 3 (desplegar para comprobar)"
    ```typescript title="src/app/country/services/country.service.ts (métodos documentados)"
      /**
       * Busca países por nombre común, oficial o alternativo mediante `/name`.
       * Consulta primero `queryCacheCountry` antes de realizar la petición HTTP.
       *
       * @param query Nombre o fragmento del país a buscar.
       * @returns Observable con el listado de países encontrados o un error controlado.
       */
      searchByCountry(query: string): Observable<Country[]> { /* ... */ }

      /**
       * Obtiene los países pertenecientes a una región geográfica (`/region/{region}`).
       *
       * Solicita hasta 100 resultados (`limit=100`, máximo del plan gratuito de v5)
       * y almacena la respuesta en `queryCacheRegion`.
       *
       * @param region Región geográfica válida de tipo {@link Region}.
       * @returns Observable con los países de la región solicitada.
       */
      searchByRegion(region: Region): Observable<Country[]> { /* ... */ }

      /**
       * Recupera el detalle de un único país a partir de su código ISO Alpha-2.
       *
       * @param code Código de 2 letras del país (p. ej. `"ES"`).
       * @returns Observable que emite el `Country` encontrado o `undefined` si no existe.
       */
      searchCountryByAlphaCode(code: string): Observable<Country | undefined> { /* ... */ }
    ```

---

### 3.4. Componentes Standalone, Signal Inputs y Signal Outputs

Compodoc detecta automáticamente `input()`, `input.required()` y `output()`, generando una tabla visual con **Entradas (`Inputs`)** y **Salidas (`Outputs`)** para cada componente. Si colocas un comentario `/** ... */` justo encima de cada señal de entrada/salida, aparecerá su descripción en esa tabla.

```typescript title="src/app/country/components/search-input/search-input.ts"
/**
 * Caja de búsqueda reutilizable con botón de envío manual y emisión automática
 * con *debounce* basado en Signals y `effect((onCleanup) => ...)`.
 *
 * @example
 * ```html
 * <country-search-input
 *   placeholder="Buscar por capital"
 *   [debounceTime]="300"
 *   (value)="query.set($event)"
 * />
 * ```
 */
@Component({
  selector: 'country-search-input',
  imports: [],
  templateUrl: './search-input.html',
})
export class SearchInput {
  /** Texto indicativo mostrado dentro del `<input>` cuando está vacío. */
  placeholder = input('Buscar');

  /** Tiempo de espera en milisegundos tras la última pulsación antes de emitir. */
  debounceTime = input(1000);

  /** Valor inicial opcional (por ejemplo, hidratado desde `queryParams`). */
  initialValue = input<string>();

  /** Evento emitido con el término de búsqueda estabilizado o enviado manualmente. */
  value = output<string>();

  /** Señal interna sincronizada con el texto actual escrito por el usuario. */
  inputValue = linkedSignal<string>(() => this.initialValue() ?? '');

  /** Efecto reactivo que programa el temporizador de debounce y lo cancela en `onCleanup`. */
  debounceEffect = effect((onCleanup) => { /* ... */ });
}
```

---

### 📝 Tarea 4: Documentar `CountryList`

Abre `src/app/country/components/country-list/country-list.ts` y añade documentación JSDoc a:
1. La clase `CountryList` (incluyendo un `@example` HTML de uso).
2. Sus cuatro `input`: `countries` (`input.required<Country[]>()`), `errorMessage`, `isLoading` e `isEmpty`.

??? success "Solución Tarea 4 (desplegar para comprobar)"
    ```typescript title="src/app/country/components/country-list/country-list.ts"
    /**
     * Componente presentacional (Dumb) que renderiza una tabla DaisyUI de países
     * junto con los estados visuales de carga, error y colección vacía.
     *
     * @example
     * ```html
     * <country-list
     *   [countries]="countryResource.value() ?? []"
     *   [errorMessage]="countryResource.error()"
     *   [isLoading]="countryResource.isLoading()"
     *   [isEmpty]="countryResource.value()?.length === 0"
     * />
     * ```
     */
    @Component({
      selector: 'country-list',
      imports: [DecimalPipe, RouterLink],
      templateUrl: './country-list.html',
    })
    export class CountryList {
      /** Colección obligatoria de países a mostrar en la tabla. */
      countries = input.required<Country[]>();

      /** Mensaje o error recibido cuando falla la petición HTTP. */
      errorMessage = input<string | unknown | null>();

      /** Indica si hay una búsqueda en curso para mostrar el spinner de carga. */
      isLoading = input<boolean>(false);

      /** Indica si la búsqueda finalizó sin resultados para mostrar el aviso vacío. */
      isEmpty = input<boolean>(false);
    }
    ```

---

## 4. Documentación de Proyecto (`README.md`) y Auditoría en Compodoc

El código bien comentado explica las piezas individuales, pero quien abre el repositorio por primera vez necesita también saber **cómo arrancar el proyecto**. Compodoc toma automáticamente el archivo **`README.md`** de la raíz como página de bienvenida del portal.

Asegúrate de que tu `README.md` incluya al menos:
1. **Descripción breve de `CountryApp`** y capturas o esquema de vistas.
2. **Requisitos previos y API Key:** cómo registrarse en REST Countries v5, configurar `environment.development.ts` y añadir `localhost` en *Allowed Origins* (CORS).
3. **Comandos principales:** `npm install`, `npm start`, `ng test --watch=false` y `npm run docs:serve`.

---

### 📝 Tarea 5: Generar el portal y superar el 75 % de cobertura documental

1. Instala `@compodoc/compodoc` como dependencia de desarrollo, añade los scripts en `package.json`, crea `.compodocrc.json` y añade `/documentation` a `.gitignore`.
2. Ejecuta `npm run docs:serve` y navega en el portal generado por:
   * **Cobertura de documentación (*Documentation coverage*):** localiza si algún archivo baja del 75 % y añade los comentarios JSDoc que falten.
   * **Rutas (*Routes*):** verifica que aparecen `/`, `/country/by-capital`, `/country/by-country`, `/country/by-region` y `/country/by/:code`.
   * **Grafo de dependencias:** comprueba visualmente que `CountryList` y `SearchInput` no tienen dependencias hacia `CountryService` (arquitectura *Smart / Dumb* limpia).
3. Ejecuta finalmente `npm run docs:check` y comprueba que finaliza sin errores.

??? success "Solución Tarea 5 (desplegar para comprobar)"
    ```bash
    # 1. Instalación
    npm install -D @compodoc/compodoc

    # 2. Comprobación de umbral mínimo (75 %)
    npm run docs:check

    # 3. Generación y apertura en navegador local
    npm run docs:serve
    ```

    Si `docs:check` muestra algún porcentaje por debajo del 75 %, abre el apartado **Documentation coverage** en el menú lateral del portal HTML: te indicará exactamente en qué archivo y qué miembro (`method`, `property`, `input` o `output`) falta el comentario `/** ... */`.
