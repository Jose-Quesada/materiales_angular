---
icon: lucide/flask-conical
title: 12. CountryApp - Testing con Vitest
---

# Sección 12: CountryApp — Pruebas Unitarias, de Integración y Routing con Vitest

Una aplicación profesional no está terminada cuando «funciona en el navegador», sino cuando cuenta con una **suite de pruebas automatizadas** que garantiza que cada pieza sigue comportándose como se espera hoy y tras cualquier cambio futuro.

En esta guía aplicamos de forma práctica todo lo aprendido en **CountryApp** (secciones 09, 10 y 11) para aprender **qué tipos de pruebas necesita una aplicación Angular moderna** y escribirlas paso a paso con **Vitest** (el *test runner* oficial por defecto en Angular CLI).

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `country-app` (Suite completa de pruebas sobre código real).
* **Herramientas (Angular 22):** **Vitest** (`ng test`), **`jsdom`**, `TestBed`, `ComponentFixture`, `provideHttpClientTesting()`, `HttpTestingController`, `RouterTestingHarness`, temporizadores simulados (`vi.useFakeTimers()`).
* **Patrones de Testing:**
    * **Patrón AAA (*Arrange, Act, Assert*):** Estructura clara de preparación, ejecución y comprobación en cada test.
    * **Aislamiento por Capas:** Pruebas puras sin `TestBed` para mappers/utilidades, HTTP simulado para servicios, *Signal Inputs/Outputs* para componentes *Dumb* y *mocks/spies* para páginas *Smart*.
* **Referencia teórica:** Si necesitas repasar la sintaxis de Vitest, los *matchers* o el funcionamiento de `TestBed` en detalle, consulta el **[Manual 18: Pruebas Unitarias y de Integración con Vitest](manual/18-testing-vitest.md)**.

``` mermaid
flowchart TD
    subgraph Capa1 ["1. Pruebas Unitarias Puras (Sin TestBed)"]
        M["<b>CountryMapper</b><br/>RESTCountry (v5) &rarr; Country<br/>Casos límite: sin capital, sin traducción"]
        V["<b>validateQueryParam()</b><br/>Normalización y valor seguro por defecto"]
    end

    subgraph Capa2 ["2. Integración HTTP (HttpTestingController)"]
        S["<b>CountryService</b><br/>URLs v5, Bearer Token, caché Map<br/>y manejo de errores 404"]
    end

    subgraph Capa3 ["3. Componentes Dumb (TestBed + Signals)"]
        CL["<b>CountryList</b><br/>setInput(), @for, DecimalPipe<br/>y estados error / vacío / carga"]
        SI["<b>SearchInput</b><br/>Eventos click/keyup, output()<br/>y debounce con vi.useFakeTimers()"]
    end

    subgraph Capa4 ["4. Páginas Smart y Rutas"]
        PG["<b>ByCapitalPage + RouterTestingHarness</b><br/>Mocks de servicio y navegación SPA"]
    end

    Capa1 ==> Capa2 ==> Capa3 ==> Capa4
```

---

## 1. Estrategia de Pruebas y Entorno Vitest en Angular 22

Desde Angular 20–22, al crear un proyecto con `ng new` ya viene configurado **Vitest** junto con **`jsdom`** (un navegador simulado en Node.js) como entorno oficial de pruebas unitarias, sustituyendo definitivamente a Karma y Jasmine.

### 1.1. Comandos esenciales en terminal

```bash
# 1. Ejecutar todos los tests en modo vigilancia (watch)
ng test

# 2. Ejecutar una sola pasada (ideal para CI o comprobar todo rápidamente)
ng test --watch=false

# 3. Generar informe de cobertura de código en consola y HTML (carpeta coverage/)
ng test --watch=false --coverage
```

!!! info "💡 Particularidades clave de Angular 22 (Zoneless + Signals)"
    * **Sin `zone.js`:** Al actualizar una entrada con `fixture.componentRef.setInput(...)` o disparar un evento del DOM, usa **`await fixture.whenStable()`** (haciendo el callback del `it` asíncrono: `async () => { ... }`) para esperar a que Angular estabilice efectos y renderizado.
    * **Convención de nombres:** Cada archivo `mi-archivo.ts` tiene su archivo hermano `mi-archivo.spec.ts` en la misma carpeta. Vitest los detecta automáticamente.

---

## 2. Capa 1: Pruebas Unitarias Puras (Sin `TestBed`)

Las clases y funciones puras de TypeScript que **no usan `inject()` ni plantillas HTML** son las más rápidas de probar: no necesitan `TestBed`, se ejecutan en milisegundos y validan la lógica de transformación de datos.

### 2.1. Probando `CountryMapper` (Ejemplo guiado)

Recordemos que `CountryMapper` protege nuestra aplicación frente a cambios en la API externa (**REST Countries v5**). Vamos a crear `src/app/country/mappers/country.mapper.spec.ts` y probar la transformación estándar y el caso de países con varias capitales:

```typescript title="src/app/country/mappers/country.mapper.spec.ts"
import { describe, expect, it } from 'vitest';
import { CountryMapper } from './country.mapper';
import type { RESTCountry } from '../interfaces/rest-countries.interface';

const createMockRestCountry = (
  overrides: Partial<RESTCountry> = {}
): RESTCountry => ({
  codes: { alpha_2: 'ES', alpha_3: 'ESP' },
  flag: {
    emoji: '🇪🇸',
    url_png: 'https://flagcdn.com/w320/es.png',
    url_svg: 'https://flagcdn.com/es.svg',
    description: 'Bandera de España',
  },
  names: {
    common: 'Spain',
    official: 'Kingdom of Spain',
    translations: {
      spa: { common: 'España', official: 'Reino de España' },
    },
  },
  capitals: [{ name: 'Madrid' }],
  population: 47351567,
  region: 'Europe',
  subregion: 'Southern Europe',
  ...overrides,
} as RESTCountry);

describe('CountryMapper', () => {
  it('debe mapear un RESTCountry v5 al modelo de dominio Country en español', () => {
    // Arrange
    const restCountry = createMockRestCountry();

    // Act
    const result = CountryMapper.mapRestCountryToCountry(restCountry);

    // Assert
    expect(result).toEqual({
      cca2: 'ES',
      flag: '🇪🇸',
      flagSvg: 'https://flagcdn.com/es.svg',
      name: 'España',
      capital: 'Madrid',
      population: 47351567,
      region: 'Europe',
      subRegion: 'Southern Europe',
    });
  });

  it('debe unir múltiples capitales separadas por coma', () => {
    const boliviaMock = createMockRestCountry({
      capitals: [{ name: 'Sucre' }, { name: 'La Paz' }],
    });

    const result = CountryMapper.mapRestCountryToCountry(boliviaMock);

    expect(result.capital).toBe('Sucre, La Paz');
  });
});
```

!!! note "🔧 Buena práctica: Factoría de Mocks (`createMockRestCountry`)"
    Definir una función auxiliar con valores por defecto y parámetro `overrides: Partial<RESTCountry>` evita repetir 30 líneas de JSON en cada `it(...)` y hace que cada prueba destaque únicamente el dato que está poniendo a prueba.

---

### 📝 Tarea 1: Casos límite en `CountryMapper`

Amplía `src/app/country/mappers/country.mapper.spec.ts` añadiendo **3 pruebas nuevas**:

1. Comprobar que si un territorio llega con `capitals: []` (o `undefined`), `capital` toma el valor `'Sin capital'`.
2. Comprobar que si `names.translations` no contiene la clave `'spa'`, `name` usa `names.common` como respaldo.
3. Comprobar que `CountryMapper.mapRestCountryArrayToCountryArray([...])` transforma correctamente un array de 2 países y devuelve un array vacío `[]` si recibe `[]`.

??? success "Solución Tarea 1 (desplegar para comprobar)"
    ```typescript title="src/app/country/mappers/country.mapper.spec.ts (Tests adicionales)"
      it('debe devolver "Sin capital" si capitals está vacío o es undefined', () => {
        const antarcticaMock = createMockRestCountry({ capitals: [] });
        const result = CountryMapper.mapRestCountryToCountry(antarcticaMock);

        expect(result.capital).toBe('Sin capital');
      });

      it('debe usar names.common si no existe traducción al español (spa)', () => {
        const noSpaMock = createMockRestCountry({
          names: {
            common: 'Wakanda',
            official: 'Kingdom of Wakanda',
            translations: {},
          },
        });

        const result = CountryMapper.mapRestCountryToCountry(noSpaMock);

        expect(result.name).toBe('Wakanda');
      });

      it('debe mapear un array completo de RESTCountry[] a Country[]', () => {
        const input = [
          createMockRestCountry({ codes: { alpha_2: 'ES', alpha_3: 'ESP' } }),
          createMockRestCountry({ codes: { alpha_2: 'FR', alpha_3: 'FRA' } }),
        ];

        const result = CountryMapper.mapRestCountryArrayToCountryArray(input);

        expect(result).toHaveLength(2);
        expect(result[0].cca2).toBe('ES');
        expect(result[1].cca2).toBe('FR');
        expect(CountryMapper.mapRestCountryArrayToCountryArray([])).toEqual([]);
      });
    ```

---

### 📝 Tarea 2: Probar la función pura `validateQueryParam`

En la sección 11 creamos `validateQueryParam(queryParam: string): Region` dentro de `by-region-page.ts` para validar el parámetro `?region=` de la URL.

1. Añade `export` delante de `function validateQueryParam(...)` en `src/app/country/pages/by-region-page/by-region-page.ts` (o muévela a un archivo de utilidades si lo prefieres).
2. Crea un bloque `describe('validateQueryParam', ...)` y comprueba:
   * Que `'europe'` devuelve `'Europe'` y `'ASIA'` devuelve `'Asia'` (insensible a mayúsculas).
   * Que un valor inválido como `'Marte'` o una cadena vacía `''` devuelven `'Americas'` por defecto.

??? success "Solución Tarea 2 (desplegar para comprobar)"
    ```typescript title="src/app/country/pages/by-region-page/validate-query-param.spec.ts"
    import { describe, expect, it } from 'vitest';
    import { validateQueryParam } from './by-region-page';

    describe('validateQueryParam', () => {
      it('debe normalizar regiones válidas sin importar mayúsculas/minúsculas', () => {
        expect(validateQueryParam('europe')).toBe('Europe');
        expect(validateQueryParam('ASIA')).toBe('Asia');
        expect(validateQueryParam('Americas')).toBe('Americas');
      });

      it('debe devolver "Americas" ante valores inválidos o cadena vacía', () => {
        expect(validateQueryParam('Marte')).toBe('Americas');
        expect(validateQueryParam('')).toBe('Americas');
      });
    });
    ```

---

## 3. Capa 2: Pruebas de Servicio e Integración HTTP (`CountryService`)

Nunca debemos hacer peticiones reales a `api.restcountries.com` en nuestros tests: consumiríamos cuota de API Key, dependeríamos de internet y los tests serían lentos e impredecibles. En su lugar, Angular ofrece **`provideHttpClientTesting()`** y **`HttpTestingController`** para interceptar las peticiones en memoria y simular respuestas o errores.

### 3.1. Configuración, petición GET, cabecera Bearer y Caché (Ejemplo guiado)

Creamos `src/app/country/services/country.service.spec.ts`:

```typescript title="src/app/country/services/country.service.spec.ts"
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import {
  HttpTestingController,
  provideHttpClientTesting,
} from '@angular/common/http/testing';
import { afterEach, beforeEach, describe, expect, it } from 'vitest';

import { CountryService } from './country.service';
import { environment } from '../../../environments/environment';
import type { RESTCountriesV5Response } from '../interfaces/rest-countries.interface';

const mockV5Response: RESTCountriesV5Response = {
  data: {
    objects: [
      {
        codes: { alpha_2: 'ES', alpha_3: 'ESP' },
        flag: {
          emoji: '🇪🇸',
          url_png: 'https://flagcdn.com/w320/es.png',
          url_svg: 'https://flagcdn.com/es.svg',
          description: 'España',
        },
        names: {
          common: 'Spain',
          official: 'Kingdom of Spain',
          translations: {
            spa: { common: 'España', official: 'Reino de España' },
          },
        },
        capitals: [{ name: 'Madrid' }],
        population: 47351567,
        region: 'Europe',
        subregion: 'Southern Europe',
      },
    ],
    meta: { total: 1, request_id: 'test-id' },
  },
} as RESTCountriesV5Response;

describe('CountryService', () => {
  let service: CountryService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [provideHttpClient(), provideHttpClientTesting()],
    });

    service = TestBed.inject(CountryService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    // Verifica que no queden peticiones HTTP pendientes sin responder
    httpMock.verify();
  });

  it('searchByCapital debe consultar /capitals con Bearer Token y devolver Country[]', () => {
    let actualCountries: unknown[] = [];

    service.searchByCapital('  Madrid  ').subscribe((countries) => {
      actualCountries = countries;
    });

    const req = httpMock.expectOne(
      (r) =>
        r.url === `${environment.restCountriesApiUrl}/capitals` &&
        r.params.get('q') === 'madrid'
    );

    expect(req.request.method).toBe('GET');
    expect(req.request.headers.get('Authorization')).toBe(
      `Bearer ${environment.restCountriesApiKey}`
    );

    req.flush(mockV5Response);

    expect(actualCountries).toHaveLength(1);
    expect((actualCountries[0] as { name: string }).name).toBe('España');
  });

  it('searchByCapital debe devolver resultados cacheados sin repetir la petición HTTP', () => {
    // 1.ª llamada: Cache Miss -> dispara HTTP
    service.searchByCapital('madrid').subscribe();
    const req = httpMock.expectOne(
      `${environment.restCountriesApiUrl}/capitals?q=madrid`
    );
    req.flush(mockV5Response);

    // 2.ª llamada: Cache Hit -> 0 peticiones HTTP nuevas
    let cachedResult: unknown[] = [];
    service.searchByCapital('MADRID').subscribe((countries) => {
      cachedResult = countries;
    });

    httpMock.expectNone(`${environment.restCountriesApiUrl}/capitals?q=madrid`);
    expect(cachedResult).toHaveLength(1);
  });
});
```

---

### 📝 Tarea 3: Simular error HTTP 404 en `searchByCapital`

Añade un `it(...)` dentro de `CountryService` que:

1. Llame a `service.searchByCapital('zzz')` y se suscriba con `{ error: (err) => ... }`.
2. Intercepte la petición con `httpMock.expectOne(...)` y simule un fallo `404 Not Found` usando `req.flush('Not Found', { status: 404, statusText: 'Not Found' })`.
3. Compruebe que el mensaje de error recibido coincide con ``No se pudieron obtener países con la búsqueda «zzz»``.

??? success "Solución Tarea 3 (desplegar para comprobar)"
    ```typescript title="src/app/country/services/country.service.spec.ts (Test de error 404)"
      it('searchByCapital debe transformar un error HTTP en un Error legible', () => {
        let capturedError: Error | undefined;

        service.searchByCapital('zzz').subscribe({
          error: (err: Error) => {
            capturedError = err;
          },
        });

        const req = httpMock.expectOne(
          `${environment.restCountriesApiUrl}/capitals?q=zzz`
        );
        req.flush('Not Found', { status: 404, statusText: 'Not Found' });

        expect(capturedError).toBeInstanceOf(Error);
        expect(capturedError?.message).toBe(
          'No se pudieron obtener países con la búsqueda «zzz»'
        );
      });
    ```

---

### 📝 Tarea 4: Probar `searchByRegion` y `searchCountryByAlphaCode`

Completa las pruebas de `CountryService` comprobando:

1. **`searchByRegion('Europe')`:** verifica que llama a `${environment.restCountriesApiUrl}/region/Europe` con `params.get('limit') === '100'` y que una segunda llamada con `'Europe'` usa `queryCacheRegion` sin lanzar otra petición HTTP.
2. **`searchCountryByAlphaCode('ES')`:** verifica que llama a `${environment.restCountriesApiUrl}/codes.alpha_2/ES` y devuelve el único objeto `Country` (no un array) usando `map((countries) => countries.at(0))`.

??? success "Solución Tarea 4 (desplegar para comprobar)"
    ```typescript title="src/app/country/services/country.service.spec.ts (Región y AlphaCode)"
      it('searchByRegion debe pedir limit=100 y cachear la región', () => {
        service.searchByRegion('Europe').subscribe();

        const req = httpMock.expectOne(
          (r) =>
            r.url === `${environment.restCountriesApiUrl}/region/Europe` &&
            r.params.get('limit') === '100'
        );
        req.flush(mockV5Response);

        let cachedCount = 0;
        service.searchByRegion('Europe').subscribe((res) => {
          cachedCount = res.length;
        });

        httpMock.expectNone(
          (r) => r.url === `${environment.restCountriesApiUrl}/region/Europe`
        );
        expect(cachedCount).toBe(1);
      });

      it('searchCountryByAlphaCode debe consultar /codes.alpha_2/ES y devolver un único Country', () => {
        let countryName = '';

        service.searchCountryByAlphaCode('ES').subscribe((country) => {
          countryName = country?.name ?? '';
        });

        const req = httpMock.expectOne(
          `${environment.restCountriesApiUrl}/codes.alpha_2/ES`
        );
        req.flush(mockV5Response);

        expect(countryName).toBe('España');
      });
    ```

---

## 4. Capa 3: Pruebas de Componentes *Dumb* (Signals, DOM y Debounce)

Los componentes presentacionales (*Dumb*) se prueban montándolos en `TestBed`, inyectando sus `input()` mediante **`fixture.componentRef.setInput(...)`**, esperando la estabilización con `await fixture.whenStable()` y consultando el DOM real renderizado en `jsdom`.

### 4.1. `CountryList`: Signal Inputs, `@for` y `DecimalPipe` (Ejemplo guiado)

Creamos `src/app/country/components/country-list/country-list.spec.ts`. Como `CountryList` utiliza `RouterLink` en su plantilla, proveemos `provideRouter([])` en `TestBed`:

```typescript title="src/app/country/components/country-list/country-list.spec.ts"
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { beforeEach, describe, expect, it } from 'vitest';

import { CountryList } from './country-list';
import type { Country } from '../../interfaces/country.interface';

const mockCountries: Country[] = [
  {
    cca2: 'ES',
    flag: '🇪🇸',
    flagSvg: 'https://flagcdn.com/es.svg',
    name: 'España',
    capital: 'Madrid',
    population: 47351567,
    region: 'Europe',
    subRegion: 'Southern Europe',
  },
];

describe('CountryList', () => {
  let fixture: ComponentFixture<CountryList>;
  let compiled: HTMLElement;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [CountryList],
      providers: [provideRouter([])],
    }).compileComponents();

    fixture = TestBed.createComponent(CountryList);
    compiled = fixture.nativeElement as HTMLElement;
  });

  it('debe renderizar la lista de países con el número correlativo y población formateada', async () => {
    fixture.componentRef.setInput('countries', mockCountries);
    await fixture.whenStable();

    const rows = compiled.querySelectorAll('tbody tr');
    expect(rows).toHaveLength(1);
    expect(rows[0].textContent).toContain('España');
    expect(rows[0].textContent).toContain('Madrid');
    expect(rows[0].textContent).toContain('47,351,567');
  });
});
```

---

### 📝 Tarea 5: Probar los estados visuales de `CountryList` (`errorMessage`, `isEmpty`, `isLoading`)

Añade **3 pruebas** en `country-list.spec.ts` pasando `fixture.componentRef.setInput('countries', [])` y verificando que:

1. Si `errorMessage` tiene el valor `'Error de red'`, el DOM muestra `'Error de red'`.
2. Si `isEmpty` es `true`, el DOM muestra `'No se encontraron resultados'`.
3. Si `isLoading` es `true`, el DOM muestra `'Buscando países'`.

??? success "Solución Tarea 5 (desplegar para comprobar)"
    ```typescript title="src/app/country/components/country-list/country-list.spec.ts (Estados)"
      it('debe mostrar el mensaje de error cuando recibe errorMessage', async () => {
        fixture.componentRef.setInput('countries', []);
        fixture.componentRef.setInput('errorMessage', 'Error de red');
        await fixture.whenStable();

        expect(compiled.textContent).toContain('Error de red');
      });

      it('debe mostrar "No se encontraron resultados" cuando isEmpty es true', async () => {
        fixture.componentRef.setInput('countries', []);
        fixture.componentRef.setInput('isEmpty', true);
        await fixture.whenStable();

        expect(compiled.textContent).toContain('No se encontraron resultados');
      });

      it('debe mostrar "Buscando países" cuando isLoading es true', async () => {
        fixture.componentRef.setInput('countries', []);
        fixture.componentRef.setInput('isLoading', true);
        await fixture.whenStable();

        expect(compiled.textContent).toContain('Buscando países');
      });
    ```

---

### 4.2. `SearchInput`: Eventos, `output()` y Debounce con `vi.useFakeTimers()`

`SearchInput` tiene un `effect((onCleanup) => ...)` con `setTimeout`. Si un test esperase 1.000 ms reales por cada caso, la suite sería lentísima. Con **`vi.useFakeTimers()`** controlamos el reloj de JavaScript al milisegundo de forma síncrona.

```typescript title="src/app/country/components/search-input/search-input.spec.ts"
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { SearchInput } from './search-input';

describe('SearchInput', () => {
  let fixture: ComponentFixture<SearchInput>;
  let component: SearchInput;
  let compiled: HTMLElement;

  beforeEach(async () => {
    vi.useFakeTimers();

    await TestBed.configureTestingModule({
      imports: [SearchInput],
    }).compileComponents();

    fixture = TestBed.createComponent(SearchInput);
    component = fixture.componentInstance;
    compiled = fixture.nativeElement as HTMLElement;
    await fixture.whenStable();
  });

  afterEach(() => {
    vi.useRealTimers();
  });

  it('debe emitir el valor inmediatamente al hacer clic en el botón Buscar', async () => {
    const emitSpy = vi.spyOn(component.value, 'emit');
    const inputEl = compiled.querySelector('input')!;
    const buttonEl = compiled.querySelector('button')!;

    inputEl.value = 'Madrid';
    buttonEl.click();

    expect(emitSpy).toHaveBeenCalledWith('Madrid');
  });
});
```

---

### 📝 Tarea 6: Probar el Debounce y la cancelación con `onCleanup`

Añade un `it(...)` en `search-input.spec.ts` que compruebe el *debounce* de `SearchInput`:

1. Configura `debounceTime` a `300` con `setInput` y espía `component.value.emit` con `vi.spyOn(...)`.
2. Limpia las llamadas iniciales del espía (`emitSpy.mockClear()`) tras estabilizar el componente.
3. Simula que el usuario escribe `'ma'` (disparando el evento `keyup` sobre el `<input>`), avanza el reloj **150 ms** (`vi.advanceTimersByTime(150)`), comprueba que **todavía no se ha emitido** `'ma'`, luego cambia el texto a `'mad'` (otro `keyup`), avanza otros **150 ms** (sigue sin emitir) y finalmente avanza **150 ms más** (300 ms desde la última tecla).
4. Verifica que `emitSpy` se ha llamado **exactamente 1 vez** y con el valor `'mad'`.

??? success "Solución Tarea 6 (desplegar para comprobar)"
    ```typescript title="src/app/country/components/search-input/search-input.spec.ts (Test de Debounce)"
      it('debe cancelar pulsaciones intermedias y emitir solo tras el debounceTime', async () => {
        fixture.componentRef.setInput('debounceTime', 300);
        await fixture.whenStable();

        const emitSpy = vi.spyOn(component.value, 'emit');
        emitSpy.mockClear();

        const inputEl = compiled.querySelector('input')!;

        // 1.ª pulsación: "ma"
        inputEl.value = 'ma';
        inputEl.dispatchEvent(new KeyboardEvent('keyup'));
        await fixture.whenStable();
        vi.advanceTimersByTime(150);
        expect(emitSpy).not.toHaveBeenCalled();

        // 2.ª pulsación antes de vencer los 300ms: "mad" (onCleanup cancela el primer timer)
        inputEl.value = 'mad';
        inputEl.dispatchEvent(new KeyboardEvent('keyup'));
        await fixture.whenStable();
        vi.advanceTimersByTime(150);
        expect(emitSpy).not.toHaveBeenCalled();

        // Completan los 300ms desde la última tecla
        vi.advanceTimersByTime(150);
        expect(emitSpy).toHaveBeenCalledTimes(1);
        expect(emitSpy).toHaveBeenCalledWith('mad');
      });
    ```

---

## 5. Capa 4: Páginas *Smart* con Mocks y Pruebas de Rutas

### 5.1. Probar `ByCapitalPage` sustituyendo `CountryService` por un Mock (Ejemplo guiado)

Una página *Smart* (`ByCapitalPage`) orquesta `SearchInput`, `CountryList` y `CountryService`. Para probarla sin tocar la red, sustituimos `CountryService` en `TestBed` usando `useValue` y una función espía `vi.fn()`:

```typescript title="src/app/country/pages/by-capital-page/by-capital-page.spec.ts"
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideRouter } from '@angular/router';
import { of } from 'rxjs';
import { beforeEach, describe, expect, it, vi } from 'vitest';

import { ByCapitalPage } from './by-capital-page';
import { CountryService } from '../../services/country.service';
import type { Country } from '../../interfaces/country.interface';

const mockCountries: Country[] = [
  {
    cca2: 'ES',
    flag: '🇪🇸',
    flagSvg: 'https://flagcdn.com/es.svg',
    name: 'España',
    capital: 'Madrid',
    population: 47351567,
    region: 'Europe',
    subRegion: 'Southern Europe',
  },
];

describe('ByCapitalPage', () => {
  let fixture: ComponentFixture<ByCapitalPage>;
  let component: ByCapitalPage;
  let countryServiceMock: { searchByCapital: ReturnType<typeof vi.fn> };

  beforeEach(async () => {
    countryServiceMock = {
      searchByCapital: vi.fn().mockReturnValue(of(mockCountries)),
    };

    await TestBed.configureTestingModule({
      imports: [ByCapitalPage],
      providers: [
        provideRouter([]),
        { provide: CountryService, useValue: countryServiceMock },
      ],
    }).compileComponents();

    fixture = TestBed.createComponent(ByCapitalPage);
    component = fixture.componentInstance;
    await fixture.whenStable();
  });

  it('debe consultar CountryService cuando cambia la señal query y mostrar el país en el DOM', async () => {
    component.query.set('Madrid');
    await fixture.whenStable();

    expect(countryServiceMock.searchByCapital).toHaveBeenCalledWith('Madrid');
    expect((fixture.nativeElement as HTMLElement).textContent).toContain('España');
  });
});
```

---

### 📝 Tarea 7: Probar las rutas con `RouterTestingHarness`

Crea `src/app/app.routes.spec.ts` utilizando `provideRouter(routes)` y **`RouterTestingHarness`** (de `@angular/router/testing`) para verificar que:

1. Navegar a `'/'` carga el componente `HomePage`.
2. Navegar a `'/ruta-que-no-existe'` redirige a `'/'` (ruta comodín `**`).
3. Navegar a `'/country/by-capital'` carga `ByCapitalPage` (lazy-loaded desde `country.routes.ts`).

??? success "Solución Tarea 7 (desplegar para comprobar)"
    ```typescript title="src/app/app.routes.spec.ts"
    import { TestBed } from '@angular/core/testing';
    import { provideRouter, Router } from '@angular/router';
    import { RouterTestingHarness } from '@angular/router/testing';
    import { provideHttpClient } from '@angular/common/http';
    import { provideHttpClientTesting } from '@angular/common/http/testing';
    import { beforeEach, describe, expect, it } from 'vitest';

    import { routes } from './app.routes';
    import { HomePage } from './shared/pages/home-page/home-page';
    import { ByCapitalPage } from './country/pages/by-capital-page/by-capital-page';

    describe('App Routes', () => {
      let harness: RouterTestingHarness;
      let router: Router;

      beforeEach(async () => {
        TestBed.configureTestingModule({
          providers: [
            provideRouter(routes),
            provideHttpClient(),
            provideHttpClientTesting(),
          ],
        });

        router = TestBed.inject(Router);
        harness = await RouterTestingHarness.create();
      });

      it('debe cargar HomePage en la ruta raíz "/"', async () => {
        const instance = await harness.navigateByUrl('/', HomePage);
        expect(instance).toBeInstanceOf(HomePage);
      });

      it('debe redirigir a "/" ante una ruta inexistente', async () => {
        await harness.navigateByUrl('/ruta-que-no-existe');
        expect(router.url).toBe('/');
      });

      it('debe cargar ByCapitalPage al navegar a "/country/by-capital"', async () => {
        await harness.navigateByUrl('/country/by-capital');
        expect(router.url).toContain('/country/by-capital');
        expect(harness.routeNativeElement?.textContent).toContain('Buscar');
      });
    });
    ```

---

## 6. Informe de Cobertura y Checklist Final

Una vez completadas todas las tareas, ejecuta:

```bash
ng test --watch=false --coverage
```

Vitest mostrará una tabla con cuatro métricas por archivo:
* **% Stmts (Sentencias):** porcentaje de instrucciones ejecutadas.
* **% Branch (Ramas):** porcentaje de caminos `if/else`, ternarios y `??` comprobados (suele ser el indicador más exigente para detectar casos borde sin probar).
* **% Funcs (Funciones):** porcentaje de métodos ejecutados.
* **% Lines (Líneas):** porcentaje de líneas cubiertas.

### Checklist antes de dar por cerrada tu suite de `CountryApp`

- [ ] Todos los archivos `.spec.ts` pasan en verde con `ng test --watch=false`.
- [ ] `CountryMapper` tiene probados casos normales y casos límite (sin capital, varias capitales, sin traducción).
- [ ] `CountryService` usa `HttpTestingController` con `httpMock.verify()` en `afterEach` (0 peticiones reales a internet).
- [ ] `SearchInput` usa `vi.useFakeTimers()` y restaura `vi.useRealTimers()` en `afterEach`.
- [ ] `CountryList` prueba sus estados de carga, vacío, error y datos usando `fixture.componentRef.setInput(...)`.
