---
icon: lucide/sliders
title: 11. CountryApp - Debounce y Caché
---

# Sección 11: CountryApp Intermedio/Avanzado — Debounce con Signals, Caché en Memoria y Query Parameters

En esta sección llevamos **CountryApp** a un estándar de producción profesional. Reemplazaremos las búsquedas manuales por **búsqueda automática reactiva con Debounce puro mediante Signals y `effect((onCleanup) => ...)`**, construiremos una **caché en memoria por endpoint basada en `Map`** dentro de nuestro servicio `@Service()`, implementaremos la pantalla de **búsqueda por región geográfica con tipos unión estrictos** y sincronizaremos el estado completo de filtros con la barra de direcciones mediante **`ActivatedRoute`, `linkedSignal()`, `Router.navigate()` y validación segura de `queryParams`**.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `country-app` (Optimización, caché en memoria y persistencia en URL).
* **Stack Tecnológico (Angular 22):** Signals, `effect((onCleanup) => ...)`, `linkedSignal()`, `@Service()`, RxJS (`of`, `tap`, `catchError`, `throwError`, `delay`), `ActivatedRoute`, `Router`, TypeScript (`Map`, `Record`, Union Types).
* **Patrones Arquitectónicos:**
    * **Signal-Based Debounce Pattern:** Temporizador en UI dentro de `SearchInput` cancelado automáticamente con `onCleanup` antes de saturar la API.
    * **In-Memory Cache Pattern:** Almacenes asociativos `Map` separados por dominio en `CountryService` (`queryCacheCapital`, `queryCacheCountry`, `queryCacheRegion`) para respuestas instantáneas (`0ms`).
    * **URL as Single Source of Truth + Input Validation:** Hidratación desde `ActivatedRoute.snapshot.queryParamMap` mediante `linkedSignal()`, actualización dinámica con `Router.navigate()` y saneamiento estricto con `validateQueryParam()`.
* **Código Fuente de Referencia:** [GitHub - DevTalles CountryApp (fin-seccion-11)](https://github.com/DevTalles-corp/angular-country-app/tree/fin-seccion-11)

![Flujo completo de CountryApp: Debounce con Signals, Persistencia en URL, Caché Map y Renderizado](assets/images/country-debounce-cache-url.svg)

---

## 1. Búsquedas Automáticas: Debounce con `effect((onCleanup) => ...)`

Hasta ahora, el usuario debía pulsar ++enter++ o hacer clic en **Buscar**. Queremos que la consulta se dispare **automáticamente mientras escribe**, pero esperando unos milisegundos tras la última tecla (*Debounce*) para no bombardear la API de REST Countries con una petición HTTP por cada carácter.

![Línea temporal del patrón Debounce con effect y onCleanup al escribir teg](assets/images/country-debounce-timeline.svg)

!!! note "¿Por qué colocar el Debounce en `SearchInput` y no en `CountryService`?"
    Por **Separación de Responsabilidades (SoC)**: el servicio (`CountryService`) tiene como única responsabilidad ejecutar peticiones HTTP y gestionar la caché, sin preocuparse de la velocidad a la que teclea el usuario. Es el componente visual de entrada (`SearchInput`) quien controla cuándo emitir el valor estabilizado hacia cualquier página que lo utilice.

### Paso 1: Proteger la API mientras probamos `(keyup)`

Si cambiamos temporalmente `(keyup.enter)` por `(keyup)` en `search-input.html`, cada tecla emitirá de inmediato hacia `ByCapitalPage` y luego al servicio. Mientras diseñamos el efecto de debounce, podemos cortocircuitar temporalmente `searchByCapital` devolviendo `of([])` (ya que `rxResource` espera un `Observable`) para comprobar las emisiones en consola sin saturar la API externa:

```typescript title="Prueba temporal en CountryService (solo durante el experimento)"
  searchByCapital(query: string): Observable<Country[]> {
    query = query.toLowerCase();
    console.log(`emitiendo valor ${query}`);
    return of([]); // Detiene temporalmente las peticiones reales mientras probamos
    // ... resto del código http.get
  }
```

*(Observa además cómo, cuando borras todo el texto y `query` queda vacío (`''`), la condición `if (!params.query) return of([]);` en `rxResource` intercepta esa cadena vacía y devuelve un array vacío sin lanzar ninguna petición HTTP).*

### Paso 2: Primer intento con `effect()` + `setTimeout` (sin limpieza)

En `src/app/country/components/search-input/search-input.ts` introducimos una señal reactiva local `inputValue` conectada al `<input>` mediante `(keyup)="inputValue.set(txtSearch.value)"`.

Para ver claramente por qué hace falta cancelar los temporizadores previos, probemos primero un `effect(() => ...)` **sin función de limpieza**, usando únicamente `setTimeout(..., 500)`:

```typescript title="src/app/country/components/search-input/search-input.ts (Paso 2: SIN onCleanup)" hl_lines="15-21"
import { Component, effect, input, output, signal } from '@angular/core';

@Component({
  selector: 'country-search-input',
  imports: [],
  templateUrl: './search-input.html',
})
export class SearchInput {
  placeholder = input('Buscar');
  value = output<string>();

  inputValue = signal<string>('');

  debounceEffect = effect(() => {
    const value = this.inputValue();

    const timeout = setTimeout(() => {
      this.value.emit(value);
    }, 500);
  });
}
```

**¿Qué ocurre si pruebas esto en el navegador y escribes `"teg"` rápido?**
En la consola seguirán apareciendo **las 3 emisiones** (`"t"`, `"te"` y `"teg"`), simplemente retrasadas 500 ms cada una. No hemos conseguido *debounce*: como nadie apaga los relojes anteriores, todos terminan cumpliéndose y disparando `this.value.emit(...)`.

### Paso 3: La función de limpieza `onCleanup` (`EffectCleanupRegisterFn`) y parametrización

Si pasas el ratón sobre `effect(...)` en VS Code, verás su firma real en TypeScript:

```typescript
effectFn: (onCleanup: EffectCleanupRegisterFn) => void
```

Fíjate en el tipo **`EffectCleanupRegisterFn`** (*función para registrar una limpieza*): Angular nos entrega automáticamente como primer parámetro una herramienta llamada `onCleanup` para que **registremos** qué código debe ejecutarse **antes** de que el efecto vuelva a dispararse (o cuando el componente se destruya).

Añadimos `onCleanup(() => clearTimeout(timeout))` y convertimos el tiempo en un `input` configurable (`debounceTime = input(1000)`):

=== "search-input.ts (Con Debounce)"
    ```typescript title="src/app/country/components/search-input/search-input.ts" hl_lines="10 14 16-26"
    import { Component, effect, input, output, signal } from '@angular/core';

    @Component({
      selector: 'country-search-input',
      imports: [],
      templateUrl: './search-input.html',
    })
    export class SearchInput {
      placeholder = input('Buscar');
      debounceTime = input(1000);

      value = output<string>();

      inputValue = signal<string>('');

      debounceEffect = effect((onCleanup) => {
        const value = this.inputValue();

        const timeout = setTimeout(() => {
          this.value.emit(value);
        }, this.debounceTime());

        onCleanup(() => {
          clearTimeout(timeout);
        });
      });
    }
    ```

=== "search-input.html"
    ```html title="src/app/country/components/search-input/search-input.html" hl_lines="9"
    <section class="flex flex-row gap-2 mt-2">
      <input
        type="text"
        class="input input-bordered mr-2 w-56"
        [placeholder]="placeholder()"
        autofocus
        #txtSearch
        (keyup.enter)="value.emit(txtSearch.value)"
        (keyup)="inputValue.set(txtSearch.value)"
      />

      <button class="btn btn-primary" (click)="value.emit(txtSearch.value)">
        Buscar
      </button>
    </section>
    ```

=== "Uso personalizado en el padre"
    ```html title="src/app/country/pages/by-capital-page/by-capital-page.html" hl_lines="4"
    <country-search-input
      placeholder="Buscar por capital"
      (value)="query.set($event)"
      [debounceTime]="300"
    />
    ```

!!! tip "¿Cómo funciona paso a paso `effect((onCleanup) => ...)`?"
    1. **Qué hacen `setTimeout` y `clearTimeout` (JavaScript nativo):**
        - **`setTimeout(funcion, milisegundos)`:** programa una «alarma» en el navegador para ejecutar `funcion` cuando pasen `milisegundos` (por ejemplo, `this.debounceTime()`). Además, devuelve un **identificador numérico** que guardamos en `const timeout`.
        - **`clearTimeout(timeout)`:** apaga esa alarma usando su identificador antes de que suene. Si se llama a tiempo, `this.value.emit(value)` **nunca llega a ejecutarse**.

    2. **¿Por qué `onCleanup` aparece arriba en `effect((onCleanup) => ...)` y otra vez abajo?**
        Puede parecer que arriba se pasa y abajo se «declara», pero en realidad **abajo NO se declara nada: se llama a una función que te dio Angular**.

        Piensa que el nombre `onCleanup` lo eliges tú (Angular no lo mira). Si lo llamaras `registrarLimpieza` y separases las dos funciones flecha, verías exactamente qué ocurre:

        ```typescript
        effect((registrarLimpieza) => {            // 1. Angular te entrega esta función arriba
          const value = this.inputValue();
          const timeout = setTimeout(() => this.value.emit(value), this.debounceTime());

          const miLimpieza = () => {               // 2. Creas la función que cancela ESTE timeout
            clearTimeout(timeout);
          };

          registrarLimpieza(miLimpieza);           // 3. LLAMAS a la función de Angular y se la entregas
        });
        ```

        Angular guarda `miLimpieza` en una lista interna (sin ejecutarla todavía) y la ejecutará cuando toque reiniciar o destruir este `effect`.

    3. **Por qué `const value = this.inputValue()` va fuera del `setTimeout`:**
        Angular solo sabe qué señales debe vigilar si se leen **directamente en el cuerpo del `effect`** (en el momento en que arranca). Si pusieras `this.inputValue()` dentro del `setTimeout`, como ese bloque se ejecuta más tarde, Angular no detectaría la señal y el `effect` **no volvería a dispararse** al escribir.

    4. **Qué ocurre paso a paso cuando el usuario escribe `"m"` → `"ma"`:**
        - **Paso 1 (tecleas `"m"`):** `inputValue()` pasa a `"m"`. Se ejecuta el `effect`, programa un temporizador (#1) de `300 ms` y entrega a `onCleanup` la función para cancelarlo *(ojo: en este momento `clearTimeout` todavía **no** se ejecuta)*.
        - **Paso 2 (100 ms después tecleas `"a"`):** `inputValue()` cambia a `"ma"`. **Antes** de volver a ejecutar el `effect`, Angular ejecuta la limpieza guardada en el Paso 1 (`clearTimeout(timeout)` **cancela el temporizador #1**) y a continuación arranca un temporizador nuevo (#2) de `300 ms` para `"ma"`.
        - **Paso 3 (dejas de escribir):** pasan los `300 ms` sin nuevas pulsaciones, nadie cancela el temporizador #2 y finalmente se ejecuta `this.value.emit("ma")`.

        ![Secuencia interna de teclas, effect, onCleanup y setTimeout al escribir m y a](assets/images/country-effect-oncleanup-pasos.svg)

    5. **Qué pasa si el usuario cambia de página antes de los `300 ms`:**
        Al destruirse el componente, Angular también ejecuta la última función entregada a `onCleanup` para cancelar el temporizador pendiente y evitar que dispare una búsqueda en una pantalla que ya se ha cerrado.

    6. **Paso final — Retirar el `return of([]);` temporal:**
        Una vez comprobado en consola que solo se emite cuando dejas de teclear, borra el `return of([]);` de prueba en `CountryService` para que vuelvan a ejecutarse las peticiones reales a la API.

---

## 2. Caché en Memoria con `Map` en `CountryService`

Si el usuario busca `"Madrid"`, luego busca `"Tegucigalpa"`, y vuelve a buscar `"Madrid"`, no tiene sentido repetir la consulta por red para la misma respuesta geográfica.

### 2.1. Seguridad en el Mapper ante búsquedas cortas (`Optional Chaining`)

Al buscar automáticamente con el debounce, términos cortos como `"te"` o `"an"` devuelven territorios especiales (como la Antártida o Macao) donde `restCountry.capitals` llega vacío (`[]`) o `undefined`. Si no proteges esa transformación, lanzará un error en consola o dejará la celda en blanco. Asegúrate de usar encadenamiento opcional y un texto de respaldo en `src/app/country/mappers/country.mapper.ts`:

```typescript title="src/app/country/mappers/country.mapper.ts (Protección con ?. en v5)" hl_lines="3-4"
    return {
      cca2: restCountry.codes.alpha_2,
      capital:
        restCountry.capitals?.map((capital) => capital.name).join(', ') ||
        'Sin capital',
      flag: restCountry.flag.emoji,
      flagSvg: restCountry.flag.url_svg,
      name:
        restCountry.names.translations?.['spa']?.common ??
        restCountry.names.common,
      population: restCountry.population,
      region: restCountry.region,
      subRegion: restCountry.subregion,
    };
```

### 2.2. ¿Por qué `Map` frente a `Record` (GifsApp), `Set` o un Objeto `{}`?

En **GifsApp** usamos **`Record<string, Gif[]>`** dentro de una `signal()`, mientras que aquí en **CountryApp** utilizamos **`Map<string, Country[]>`**. ¿Por qué cambiamos?

!!! info "📖 Concepto Clave: `Map` vs `Record` vs `Set`"
    * **`Record<K, V>` (Objeto literal `{}` de JS):** `Record` es un tipo de utilidad de TypeScript, pero en tiempo de ejecución sigue siendo un **objeto plano `{}`**. Es ideal cuando necesitas **serializar a JSON** (por ejemplo, para guardar en `localStorage` como en GifsApp) o trabajar con objetos inmutables (`{ ...cache, [key]: value }`). Sin embargo, hereda propiedades de `Object.prototype` (buscar la clave `"toString"` o `"constructor"` devolvería una función nativa en lugar de `undefined`) y no tiene `.size` ni `.clear()`.
    * **`Set<T>`:** almacena únicamente valores únicos (como un array sin duplicados), pero **no** permite asociar una clave de búsqueda (`"madrid"`) con un resultado (`Country[]`).
    * **`Map<K, V>` (elegido aquí):** colección clave-valor nativa optimizada para cachés dinámicas en memoria. Ofrece una API limpia (`.has(key)`, `.get(key)`, `.set(key, value)`, `.clear()`, `.size`), **evita colisiones** con propiedades heredadas (`toString`, `constructor`) y acepta claves tipadas como `string` o el tipo unión `Region`.

| Criterio | `Record<K, V>` (GifsApp) | `Map<K, V>` (CountryApp) | `Set<T>` |
| :--- | :--- | :--- | :--- |
| **Naturaleza en JS** | Objeto plano `{}` | Colección diccionario nativa (clave → valor) | Colección nativa de valores únicos (sin clave) |
| **Operaciones** | `obj[key]`, `Object.keys(obj).length` | `.has(k)`, `.get(k)`, `.set(k, v)`, `.size`, `.clear()` | `.add(v)`, `.has(v)`, `.delete(v)`, `.size`, `.clear()` |
| **Riesgo de colisión** | Sí (`toString`, `constructor`...) | Ninguno (espacio de claves limpio) | Ninguno (solo almacena valores únicos) |
| **Guardar en `localStorage`** | Directo con `JSON.stringify()` | Requiere `Array.from(map.entries())` | Requiere `Array.from(set)` o `[...set]` |
| **Cuándo elegirlo** | Caché en `signal()` o persistencia JSON | Caché pura en memoria dentro de un servicio | Listas sin duplicados (ej. etiquetas, IDs ya visitados) |
| **Documentación oficial** | [MDN `Object`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object) · [TS `Record`](https://www.typescriptlang.org/docs/handbook/utility-types.html#recordkeys-type) | [MDN `Map`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Map) | [MDN `Set`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Set) |

### 2.3. Flujo *Cache Hit* (`of(...)`) vs *Cache Miss* (`tap(...)`) en `CountryService`

Declaramos almacenes privados independientes por endpoint (`queryCacheCapital` y `queryCacheCountry`, más `queryCacheRegion` que añadiremos en el punto 3) dentro de `CountryService` decorado con **`@Service()`** en Angular 22:

```typescript title="src/app/country/services/country.service.ts (REST Countries v5 con Caché en Capital y País)" hl_lines="3 17-18 23-26 38 51-53 64"
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { inject, Service } from '@angular/core';
import { map, Observable, catchError, throwError, delay, of, tap } from 'rxjs';

import { environment } from '../../../environments/environment';
import type { RESTCountriesV5Response } from '../interfaces/rest-countries.interface';
import type { Country } from '../interfaces/country.interface';
import { CountryMapper } from '../mappers/country.mapper';

@Service()
export class CountryService {
  private http = inject(HttpClient);
  private headers = new HttpHeaders({
    Authorization: `Bearer ${environment.restCountriesApiKey}`,
  });

  private queryCacheCapital = new Map<string, Country[]>();
  private queryCacheCountry = new Map<string, Country[]>();

  searchByCapital(query: string): Observable<Country[]> {
    query = query.toLowerCase().trim();

    // 1. Cache Hit: si la clave existe, devolvemos inmediatamente un Observable con los datos en memoria
    if (this.queryCacheCapital.has(query)) {
      return of(this.queryCacheCapital.get(query) ?? []);
    }

    // 2. Cache Miss: consultamos HTTP (REST Countries v5) y guardamos el resultado en Map con tap()
    return this.http
      .get<RESTCountriesV5Response>(`${environment.restCountriesApiUrl}/capitals`, {
        headers: this.headers,
        params: { q: query },
      })
      .pipe(
        map((resp) =>
          CountryMapper.mapRestCountryArrayToCountryArray(resp.data.objects)
        ),
        tap((countries) => this.queryCacheCapital.set(query, countries)),
        catchError((error) => {
          console.log('Error fetching ', error);
          return throwError(
            () => new Error(`No se pudieron obtener países con la búsqueda «${query}»`)
          );
        })
      );
  }

  searchByCountry(query: string): Observable<Country[]> {
    query = query.toLowerCase().trim();

    if (this.queryCacheCountry.has(query)) {
      return of(this.queryCacheCountry.get(query) ?? []);
    }

    return this.http
      .get<RESTCountriesV5Response>(`${environment.restCountriesApiUrl}/name`, {
        headers: this.headers,
        params: { q: query },
      })
      .pipe(
        map((resp) =>
          CountryMapper.mapRestCountryArrayToCountryArray(resp.data.objects)
        ),
        tap((countries) => this.queryCacheCountry.set(query, countries)),
        delay(2000),
        catchError((error) => {
          console.log('Error fetching ', error);
          return throwError(
            () => new Error(`No se pudieron obtener países con la búsqueda «${query}»`)
          );
        })
      );
  }
}
```

* **`tap((countries) => ...)`:** es un operador RxJS de efectos secundarios (*side-effect*). Recibe el array ya transformado por `map(...)`, lo almacena en el `Map` y deja pasar exactamente los mismos datos sin alterarlos.
* **`return of(this.queryCacheCapital.get(query) ?? []);`:** envuelve el array cacheado en un `Observable` porque la firma del método y `rxResource()` esperan un flujo reactivo (incluso podríamos encadenar `.pipe(...)` sobre ese `of()` si alguna vez fuera necesario). En la pestaña **Network** comprobarás que al repetir búsquedas previas no se dispara ninguna petición HTTP nueva.

---

## 3. Búsqueda por Región Geográfica (`Region`, Caché y Botones Activos)

En la vista *Por región* no queremos texto libre, sino una botonera cerrada con las seis regiones admitidas por REST Countries.

### Paso 1: Definir el tipo unión estricto `Region`

Creamos `src/app/country/interfaces/region.type.ts`:

```typescript title="src/app/country/interfaces/region.type.ts"
export type Region =
  | 'Africa'
  | 'Americas'
  | 'Asia'
  | 'Europe'
  | 'Oceania'
  | 'Antarctic';
```

### Paso 2: Implementar `searchByRegion` y `ByRegionPage`

Con el tipo `Region` definido, ya tienes todo lo necesario para construir la pantalla completa reutilizando lo aprendido sobre caché `Map`, `rxResource` y `CountryList`:

!!! tip "🧩 Tarea Práctica: Búsqueda por Región Geográfica (`CountryService` + `ByRegionPage`)"
    1. **En `CountryService`:**
        - Declara una nueva caché privada `queryCacheRegion` de tipo `Map<Region, Country[]>`.
        - Implementa `searchByRegion(region: Region): Observable<Country[]>` consultando el endpoint `${environment.restCountriesApiUrl}/region/${region}` con tus cabeceras `headers`, `params: { limit: 100 }` *(REST Countries v5 pagina por defecto a 25; 100 es el máximo del plan gratuito)*, transformación con `CountryMapper`, guardado en `queryCacheRegion` y gestión de errores con `catchError`.
    2. **En `ByRegionPage` (`by-region-page.ts` y `by-region-page.html`):**
        - Define el array `regions: Region[]` con las 6 regiones y una señal `selectedRegion = signal<Region | null>(null)`.
        - Dibuja los 6 botones con `@for` aplicando la clase activa `btn-primary` únicamente al botón de la región seleccionada (`selectedRegion() === region`).
        - Conecta `rxResource` (`params` + `stream`) a `countryService.searchByRegion(...)` (devolviendo `of([])` si no hay región seleccionada) y pasa los resultados y estados a `<country-list />`.

??? success "Ver solución propuesta (`searchByRegion` y `ByRegionPage`)"
    === "country.service.ts (searchByRegion)"
        ```typescript title="src/app/country/services/country.service.ts (Método searchByRegion en v5)" hl_lines="1 6-8 10-14 16-19"
          private queryCacheRegion = new Map<Region, Country[]>();

          searchByRegion(region: Region): Observable<Country[]> {
            const url = `${environment.restCountriesApiUrl}/region/${region}`;

            if (this.queryCacheRegion.has(region)) {
              return of(this.queryCacheRegion.get(region) ?? []);
            }

            return this.http
              .get<RESTCountriesV5Response>(url, {
                headers: this.headers,
                params: { limit: 100 }, // v5 pagina por defecto a 25 resultados; 100 es el máximo del plan gratuito
              })
              .pipe(
                map((resp) =>
                  CountryMapper.mapRestCountryArrayToCountryArray(resp.data.objects)
                ),
                tap((countries) => this.queryCacheRegion.set(region, countries)),
                catchError((error) => {
                  console.log('Error fetching ', error);
                  return throwError(
                    () => new Error(`No se pudieron obtener países de la región «${region}»`)
                  );
                })
              );
          }
        ```

    === "by-region-page.ts (Fase 1)"
        ```typescript title="src/app/country/pages/by-region-page/by-region-page.ts (Fase inicial)" hl_lines="26 28-35"
        import { Component, inject, signal } from '@angular/core';
        import { rxResource } from '@angular/core/rxjs-interop';
        import { of } from 'rxjs';

        import { CountryList } from '../../components/country-list/country-list';
        import { Region } from '../../interfaces/region.type';
        import { CountryService } from '../../services/country.service';

        @Component({
          selector: 'app-by-region-page',
          imports: [CountryList],
          templateUrl: './by-region-page.html',
        })
        export class ByRegionPage {
          countryService = inject(CountryService);

          public regions: Region[] = [
            'Africa',
            'Americas',
            'Asia',
            'Europe',
            'Oceania',
            'Antarctic',
          ];

          selectedRegion = signal<Region | null>(null);

          countryResource = rxResource({
            params: () => ({ region: this.selectedRegion() }),
            stream: ({ params }) => {
              if (!params.region) return of([]);

              return this.countryService.searchByRegion(params.region);
            },
          });
        }
        ```

    === "by-region-page.html"
        ```html title="src/app/country/pages/by-region-page/by-region-page.html" hl_lines="6-13"
        <h1 class="text-2xl">Por región</h1>
        <h3 class="text-lg">Seleccione una región</h3>

        <section class="row mt-2">
          <div class="flex-col">
            @for (region of regions; track region) {
            <button
              class="btn mr-2 btn-outline w-[100px]"
              (click)="selectedRegion.set(region)"
              [class.btn-primary]="selectedRegion() === region"
            >
              {{ region }}
            </button>
            }
          </div>
        </section>

        <country-list
          [countries]="countryResource.value() ?? []"
          [errorMessage]="countryResource.error()"
          [isEmpty]="countryResource.value()?.length === 0"
          [isLoading]="countryResource.isLoading()"
        />
        ```

*(Nota sobre el repositorio del curso: en la rama original `fin-seccion-11` hubo un pequeño error tipográfico al comprobar `this.queryCacheCountry.has(region)` en lugar de `this.queryCacheRegion.has(region)`. En la solución anterior lo corregimos usando `this.queryCacheRegion` para que la caché de regiones funcione correctamente).*

---

## 4. Preservación de Estado en la URL con Query Parameters (en 3 Fases)

Si el usuario busca `"madrid"`, entra a ver la ficha de España (`/country/by/ESP`) y pulsa **Volver**, Angular destruye y recrea `ByCapitalPage` desde cero, dejando el buscador vacío.

Podríamos pensar en guardar un `lastQuery` en `CountryService`, pero esa solución **no resuelve recargas (`F5`) ni permite compartir un enlace con resultados** a otro usuario. La solución arquitectónica correcta es reflejar el filtro activo en los **Query Parameters de la URL** (`/country/by-capital?query=madrid`).

!!! info "📖 Para saber más: Manual de Referencia"
    Para profundizar en `linkedSignal()`, `ActivatedRoute` y navegación con `queryParams`, consulta:

    * **[Manual de Referencia: 05. Signals y Reactividad (`linkedSignal`)](manual/05-signals.md#linkedsignal)**
    * **[Manual de Referencia: 11. Angular Router y Navegación](manual/11-router.md)**

### Fase 1: Lectura del `queryParam` inicial e hidratación con `linkedSignal()`

!!! note "📖 ¿Qué significa «hidratar» un componente?"
    En desarrollo web, **hidratar** el estado consiste en **precargar las señales y los campos de un componente nada más arrancar con un dato externo** (en este caso, el parámetro `?query=madrid` de la URL), en lugar de dejarlos vacíos por defecto. Sirve para que, al recargar la página o volver atrás, la pantalla «recupere la memoria» y muestre inmediatamente la búsqueda anterior. *(Nota: en aplicaciones SSR también se llama hidratación al proceso por el que Angular activa en el navegador el HTML generado en el servidor; aquí lo usamos en su sentido de precarga de estado desde la URL).*

Cuando entramos a `/country/by-capital?query=madrid`, necesitamos que ocurran dos cosas a la vez:

1. Que `ByCapitalPage` lea `?query=madrid` al montarse.
2. Que `<country-search-input>` rellene la caja de texto con `"madrid"`.

#### ¿Por qué necesitamos `linkedSignal()` y no solo `signal()` o `computed()`?

* Si usamos `inputValue = signal<string>('')`, ignora el `[initialValue]` (`"madrid"`) que le pasa el padre. Como `debounceEffect` **se ejecuta siempre una primera vez al crearse el componente** (aunque nadie haya tecleado nada), leerá `""` y tras `debounceTime` milisegundos ejecutará `this.value.emit("")`; el padre recibirá `(value)="query.set($event)"` y ejecutará `query.set("")`, **sobrescribiendo `"madrid"` y borrando los resultados de la pantalla**.
* Si usáramos `computed(() => this.initialValue() ?? '')`, sería **de solo lectura** y no podríamos hacer `(keyup)="inputValue.set(txtSearch.value)"`.
* **`linkedSignal()`** nos da exactamente lo mejor de ambos mundos: crea una **señal escribible** (`WritableSignal`) cuyo valor inicial se calcula automáticamente a partir de una función origen (`() => this.initialValue() ?? ''`) y que aun así podemos mutar con `.set()` al teclear.

Actualizamos primero `SearchInput` añadiendo `initialValue` y cambiando `inputValue` a `linkedSignal`:

=== "search-input.ts (Completo)"
    ```typescript title="src/app/country/components/search-input/search-input.ts" hl_lines="5 17 21"
    import {
      Component,
      effect,
      input,
      linkedSignal,
      output,
    } from '@angular/core';

    @Component({
      selector: 'country-search-input',
      imports: [],
      templateUrl: './search-input.html',
    })
    export class SearchInput {
      placeholder = input('Buscar');
      debounceTime = input(1000);
      initialValue = input<string>();

      value = output<string>();

      inputValue = linkedSignal<string>(() => this.initialValue() ?? '');

      debounceEffect = effect((onCleanup) => {
        const value = this.inputValue();

        const timeout = setTimeout(() => {
          this.value.emit(value);
        }, this.debounceTime());

        onCleanup(() => {
          clearTimeout(timeout);
        });
      });
    }
    ```

=== "search-input.html (Completo)"
    ```html title="src/app/country/components/search-input/search-input.html" hl_lines="10"
    <section class="flex flex-row gap-2 mt-2">
      <input
        type="text"
        class="input input-bordered mr-2 w-56"
        [placeholder]="placeholder()"
        autofocus
        #txtSearch
        (keyup.enter)="value.emit(txtSearch.value)"
        (keyup)="inputValue.set(txtSearch.value)"
        [value]="inputValue()"
      />

      <button class="btn btn-primary" (click)="value.emit(txtSearch.value)">
        Buscar
      </button>
    </section>
    ```

Ahora leemos la fotografía inicial (`snapshot`) de la ruta en `ByCapitalPage` y la conectamos mediante `linkedSignal`:

```typescript title="src/app/country/pages/by-capital-page/by-capital-page.ts (Fase 1: Lectura)" hl_lines="1 4 6"
  activatedRoute = inject(ActivatedRoute);

  // Tomamos el snapshot inicial porque tras montar el componente los cambios los dicta el usuario
  queryParam = this.activatedRoute.snapshot.queryParamMap.get('query') ?? '';

  query = linkedSignal(() => this.queryParam);
```

!!! info "📖 ¿Por qué usamos `.snapshot` aquí en lugar de suscribirnos a `queryParamMap`?"
    `ActivatedRoute` ofrece dos formas de leer los parámetros de consulta (`?query=...`):

    * **Suscripción reactiva (`activatedRoute.queryParamMap.subscribe(...)` o `toSignal`):** mantiene un canal abierto que vuelve a emitir cada vez que cambia la URL **mientras sigues en la misma pantalla**. Es ideal cuando elementos externos (como un paginador `?page=2` o enlaces en una barra lateral) cambian los *query params* sin recrear el componente.
    * **Lectura puntual (`.snapshot.queryParamMap.get('query')`):** toma una única **«foto fija»** en el instante en que se crea el componente, sin abrir ninguna suscripción. **Aquí es la opción adecuada** porque, una vez abierta `ByCapitalPage`, quien manda sobre la búsqueda es el propio usuario escribiendo en el buscador (y será el componente quien actualice la URL en la Fase 2, evitando así suscripciones innecesarias o posibles bucles).

    *(Consulta más detalles en [Manual 11: Query Params (`queryParams`, `queryParamMap`)](manual/11-router.md#query-params-queryparams-queryparammap)).*

### Fase 2: Escritura dinámica de `queryParams` en la URL con `Router.navigate()`

Con la Fase 1 ya podemos abrir directamente `/country/by-capital?query=madrid` y ver los resultados. Sin embargo, si el usuario borra `"madrid"` y busca `"tegu"`, la barra de direcciones sigue mostrando `?query=madrid`.

Para mantener la URL sincronizada, inyectamos **`Router`** y navegamos programáticamente dentro del `stream` de `rxResource` justo después de comprobar `if (!params.query) return of([]);`:

=== "ByCapitalPage (Completo)"
    ```typescript title="src/app/country/pages/by-capital-page/by-capital-page.ts" hl_lines="3 17-18 20 22 29-33"
    import { Component, inject, linkedSignal } from '@angular/core';
    import { rxResource } from '@angular/core/rxjs-interop';
    import { ActivatedRoute, Router } from '@angular/router';
    import { of } from 'rxjs';

    import { SearchInput } from '../../components/search-input/search-input';
    import { CountryList } from '../../components/country-list/country-list';
    import { CountryService } from '../../services/country.service';

    @Component({
      selector: 'app-by-capital-page',
      imports: [SearchInput, CountryList],
      templateUrl: './by-capital-page.html',
    })
    export class ByCapitalPage {
      countryService = inject(CountryService);
      activatedRoute = inject(ActivatedRoute);
      router = inject(Router);

      queryParam = this.activatedRoute.snapshot.queryParamMap.get('query') ?? '';

      query = linkedSignal(() => this.queryParam);

      countryResource = rxResource({
        params: () => ({ query: this.query() }),
        stream: ({ params }) => {
          if (!params.query) return of([]);

          this.router.navigate(['/country/by-capital'], {
            queryParams: {
              query: params.query,
            },
          });

          return this.countryService.searchByCapital(params.query);
        },
      });
    }
    ```

=== "by-capital-page.html"
    ```html title="src/app/country/pages/by-capital-page/by-capital-page.html" hl_lines="5"
    <country-search-input
      placeholder="Buscar por capital"
      (value)="query.set($event)"
      [debounceTime]="300"
      [initialValue]="query()"
    />

    <country-list
      [countries]="countryResource.value() ?? []"
      [errorMessage]="countryResource.error()"
      [isEmpty]="countryResource.value()?.length === 0"
      [isLoading]="countryResource.isLoading()"
    />
    ```

!!! warning "¿Por qué `queryParams` va en el segundo argumento (`NavigationExtras`)?"
    * Si escribieras `this.router.navigate(['/country/by-capital', request.query])`, Angular buscaría una ruta configurada como `by-capital/:algo` (segmento obligatorio de ruta), provocando un error de enrutamiento.
    * Al pasar `{ queryParams: { query: request.query } }` como segundo argumento (*NavigationExtras*), Angular construye una URL opcional (`/country/by-capital?query=...`) e incluso **escapa automáticamente caracteres especiales y espacios** (por ejemplo `"San José"` → `?query=San%20Jos%C3%A9`).

#### 🎯 Tarea Práctica: Sincronizar `queryParams` y `linkedSignal` en `ByCountryPage`

##### 📋 Enunciado del Reto

Replica exactamente el mismo mecanismo de sincronización con la URL que acabas de construir en `ByCapitalPage` dentro de **`ByCountryPage`**:

1. Inyecta `ActivatedRoute` y `Router` en `by-country-page.ts`.
2. Lee el parámetro inicial `'query'` desde `activatedRoute.snapshot.queryParamMap` (con respaldo `''`) e inicializa `query` mediante **`linkedSignal()`**.
3. Dentro del `loader` de `rxResource`, actualiza la URL con `this.router.navigate(['/country/by-country'], { queryParams: { query: request.query } })`.
4. En `by-country-page.html`, pasa **`[initialValue]="query()"`** al componente `<country-search-input />` para que el campo de texto también se hidrate al recargar la página.

##### ⏸️ Reto Práctico: ¡Inténtalo tú mismo!

!!! exercise "Pausa de Trabajo Autónomo"
    Detente aquí e implementa la sincronización completa en `ByCountryPage` antes de consultar la solución.

    **Criterio de éxito:** Busca `"costa"` en **Por país**, comprueba que la URL cambia a `/country/by-country?query=costa` y pulsa ++f5++. Al recargar, tanto la caja de búsqueda como la tabla deben conservar `"costa"` y sus resultados.

##### ⚠️ Errores Típicos

* **Dejar `'/country/by-capital'` por copiar y pegar:** en `router.navigate(...)` debes apuntar a **`['/country/by-country']`**; de lo contrario, al buscar un país te redirigirá a la pantalla de capitales.
* **Olvidar `[initialValue]="query()"` en `by-country-page.html`:** la búsqueda funcionaría al recargar, pero la caja de texto aparecería vacía.

##### ✅ Solución de la Tarea Práctica

=== "by-country-page.ts"
    ```typescript title="src/app/country/pages/by-country-page/by-country-page.ts" hl_lines="18-19 21 23 30-34"
    import { Component, inject, linkedSignal } from '@angular/core';
    import { rxResource } from '@angular/core/rxjs-interop';
    import { ActivatedRoute, Router } from '@angular/router';
    import { of } from 'rxjs';

    import { SearchInput } from '../../components/search-input/search-input';
    import { CountryList } from '../../components/country-list/country-list';
    import { CountryService } from '../../services/country.service';

    @Component({
      selector: 'app-by-country-page',
      imports: [SearchInput, CountryList],
      templateUrl: './by-country-page.html',
    })
    export class ByCountryPage {
      countryService = inject(CountryService);

      activatedRoute = inject(ActivatedRoute);
      router = inject(Router);

      queryParam = this.activatedRoute.snapshot.queryParamMap.get('query') ?? '';

      query = linkedSignal(() => this.queryParam);

      countryResource = rxResource({
        params: () => ({ query: this.query() }),
        stream: ({ params }) => {
          if (!params.query) return of([]);

          this.router.navigate(['/country/by-country'], {
            queryParams: {
              query: params.query,
            },
          });

          return this.countryService.searchByCountry(params.query);
        },
      });
    }
    ```

=== "by-country-page.html"
    ```html title="src/app/country/pages/by-country-page/by-country-page.html" hl_lines="4"
    <country-search-input
      (value)="query.set($event)"
      placeholder="Buscar por país"
      [initialValue]="query()"
    />

    <country-list
      [countries]="countryResource.value() ?? []"
      [errorMessage]="countryResource.error()"
      [isEmpty]="countryResource.value()?.length === 0"
      [isLoading]="countryResource.isLoading()"
    />
    ```

### Fase 3: Validación estricta de `queryParams` en `ByRegionPage`

En `ByRegionPage` también queremos guardar la región elegida en la URL (`?region=Europe`). Pero existe un riesgo importante: **cualquier usuario puede editar manualmente la barra de direcciones** y escribir `/country/by-region?region=Oceania123123` (o `?region=aMeriCas`).

Si confiáramos ciegamente en una aserción de TypeScript como `queryParam as Region`, en tiempo de ejecución pasaríamos `"Oceania123123"` a REST Countries y la petición fallaría con un error `404 Not Found`.

Para blindar la vista, creamos una **función pura validadora `validateQueryParam(queryParam: string): Region`** con un diccionario `Record<string, Region>` que normaliza a minúsculas y aplica un valor seguro por defecto (`'Americas'`) si el parámetro no existe o es inválido:

```typescript title="src/app/country/pages/by-region-page/by-region-page.ts (Completo con validación)" hl_lines="10-23 42-43 45 47-49 56-60"
import { Component, inject, linkedSignal } from '@angular/core';
import { rxResource } from '@angular/core/rxjs-interop';
import { ActivatedRoute, Router } from '@angular/router';
import { of } from 'rxjs';

import { CountryList } from '../../components/country-list/country-list';
import { Region } from '../../interfaces/region.type';
import { CountryService } from '../../services/country.service';

function validateQueryParam(queryParam: string): Region {
  queryParam = queryParam.toLowerCase();

  const validRegions: Record<string, Region> = {
    africa: 'Africa',
    americas: 'Americas',
    asia: 'Asia',
    europe: 'Europe',
    oceania: 'Oceania',
    antarctic: 'Antarctic',
  };

  return validRegions[queryParam] ?? 'Americas';
}

@Component({
  selector: 'app-by-region-page',
  imports: [CountryList],
  templateUrl: './by-region-page.html',
})
export class ByRegionPage {
  countryService = inject(CountryService);

  public regions: Region[] = [
    'Africa',
    'Americas',
    'Asia',
    'Europe',
    'Oceania',
    'Antarctic',
  ];

  activatedRoute = inject(ActivatedRoute);
  router = inject(Router);

  queryParam = this.activatedRoute.snapshot.queryParamMap.get('region') ?? '';

  selectedRegion = linkedSignal<Region>(() =>
    validateQueryParam(this.queryParam)
  );

  countryResource = rxResource({
    params: () => ({ region: this.selectedRegion() }),
    stream: ({ params }) => {
      if (!params.region) return of([]);

      this.router.navigate(['/country/by-region'], {
        queryParams: {
          region: params.region,
        },
      });

      return this.countryService.searchByRegion(params.region);
    },
  });
}
```

De este modo:
* Si alguien comparte `/country/by-region?region=eUrOpE`, se normaliza a `'Europe'`.
* Si alguien entra a `/country/by-region` sin parámetro o escribe `?region=abc123`, cae con seguridad en `'Americas'`.

---

## 💡 Evolución Angular 22: Vinculación Declarativa y `linkedSignal` Estable

!!! tip "1. `linkedSignal()` estable en Angular 22"
    En Angular 19 `linkedSignal()` nació marcado en *Developer Preview*. En **Angular 22** es una primitiva **100% estable** y la forma recomendada siempre que una señal local editable necesite derivar su valor inicial (o reiniciarse automáticamente) desde otra señal o `@Input`/`input()`.

!!! tip "2. Lectura de Query Params con `withComponentInputBinding()`"
    Si prefieres una alternativa puramente declarativa a `inject(ActivatedRoute).snapshot.queryParamMap` en casos reactivos continuos, activa `withComponentInputBinding()` en `provideRouter(routes, withComponentInputBinding())`. Esto permite recibir el query param directamente como un Signal Input en el componente:
    ```typescript
    // Si la URL es /country/by-capital?query=madrid
    queryParam = input<string>('', { alias: 'query' });
    query = linkedSignal(() => this.queryParam() ?? '');
    ```
    Además, **Angular 22** se integra con la **Navigation API** del navegador para preservar el historial y las transiciones sin re-peticiones innecesarias al usar Atrás/Adelante.

---

## 📝 Evaluación y Preguntas para el Aula

??? question "¿Por qué en `debounceEffect` debemos leer `this.inputValue()` fuera del `setTimeout` y limpiar con `onCleanup`?"
    **Respuesta:** Por dos motivos complementarios:
    1. Angular solo detecta dependencias de un `effect()` si se leen de forma **síncrona** durante su ejecución; si leyéramos `this.inputValue()` solo dentro del `setTimeout`, el efecto nunca volvería a ejecutarse al teclear.
    2. Sin `onCleanup(() => clearTimeout(timeout))`, cada tecla simplemente retrasaría todas las emisiones N milisegundos en vez de cancelar las anteriores.

??? question "¿Por qué elegimos `Map` frente a `Set` u objetos `{}` para la caché de `CountryService`?"
    **Respuesta:** Un `Set` solo guarda valores únicos sin clave asociativa, mientras que `Map<string, Country[]>` está diseñado específicamente para almacenar pares clave-valor (`término -> países`) con métodos limpios (`.has()`, `.get()`, `.set()`) y soporte nativo para tipos como `Region`.

??? question "¿Qué problema resolvemos con `linkedSignal()` en `SearchInput` que no resuelven ni `signal()` ni `computed()`?"
    **Respuesta:** `signal(this.initialValue())` toma una instantánea fija al crearse (ignora cambios posteriores y puede quedar desfasado si `initialValue` llega vacío), mientras que `computed()` es de solo lectura y no permite escribir con `(keyup)="inputValue.set(...)"`. **`linkedSignal()`** se sincroniza con `initialValue()` **y** sigue siendo escribible manualmente por el usuario.

??? question "¿Por qué usar `validateQueryParam()` en `ByRegionPage` en vez de `queryParam as Region`?"
    **Respuesta:** Porque `as Region` es una aserción de TypeScript que **desaparece al compilar a JavaScript**. Si un usuario modifica la URL a `?region=Marte`, la app enviaría una petición inválida y devolvería error 404. `validateQueryParam` verifica en tiempo de ejecución contra el diccionario `validRegions` y garantiza un valor `Region` válido.

---

## 📚 Material de Referencia y Profundización

* [Manual de Referencia: 05. Signals y Reactividad (`effect`, `linkedSignal`, `rxResource`)](manual/05-signals.md)
* [Manual de Referencia: 09. Servicios e Inyección de Dependencias (`@Service()` y caché)](manual/09-servicios.md)
* [Manual de Referencia: 10. Cliente HTTP y Comunicación con APIs (`tap`, `of`, `catchError`)](manual/10-http.md)
* [Manual de Referencia: 11. Angular Router y Navegación (`queryParams`, `ActivatedRoute`, `Router`)](manual/11-router.md)
* [MDN: JavaScript `Map`](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Map)
