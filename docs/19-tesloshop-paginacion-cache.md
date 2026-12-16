---
icon: lucide/layers
title: 19. TesloShop - Paginación y Caché
---

# Sección 19: TesloShop — Paginación Reactiva por URL, `linkedSignal` y Caché en Memoria

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-signals">linkedSignal · toSignal</span>
  <span class="badge badge-standalone">QueryParams</span>
  <span class="badge badge-pro">Map Cache Hit/Miss</span>
</div>

Cargar cientos de productos de golpe penaliza el rendimiento, consume ancho de banda innecesario y empeora la experiencia de usuario. En esta unidad implementamos un sistema de **paginación profesional sincronizada con la URL (`?page=N`)** utilizando **`linkedSignal()`**, **`toSignal()`** y **`rxResource()`**, y lo combinamos con una **caché de doble nivel en memoria (`Map`)** en `ProductsService` para que navegar entre páginas ya visitadas sea instantáneo.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `teslo-shop` (módulo `@shared` de paginación reutilizable + optimización de caché en `@products`).
* **Stack Tecnológico (Angular 22):** `linkedSignal()`, `computed()`, `input()`, `toSignal()`, `ActivatedRoute.queryParamMap`, `[queryParams]="{ page }"`, `rxResource({ params, stream })`, `of()` y `tap()` de RxJS, estructuras `Map<string, ProductsResponse>` y `Map<string, Product>`.
* **Patrones Arquitectónicos:**
  * **URL como fuente única de verdad:** si el usuario recarga la página en `/?page=3`, comparte el enlace o pulsa *Atrás* en el navegador, la aplicación restaura la página exacta.
  * **Cache-Aside en cliente (`Map`):** comprobación previa en memoria antes de lanzar tráfico HTTP y almacenamiento transparente con `tap`.
* **Código Fuente Base de Referencia:** [GitHub - DevTalles Angular TesloShop (`fin-seccion-19`)](https://github.com/DevTalles-corp/angular-tesloshop/tree/fin-seccion-19) *(adaptado a Angular 22 y sintaxis `params`/`stream`)*.

![Flujo reactivo de paginación por URL con PaginationService, rxResource, caché Map y linkedSignal](assets/images/tesloshop-paginacion-cache.svg)

!!! info "📖 Referencias Oficiales y Manual de Consulta"
    * **Manual de Referencia del Curso:** [11. Query Params (`queryParamMap`)](manual/11-router.md#query-params-queryparams-queryparammap) · [10. `rxResource()` e integración con RxJS](manual/10-http.md#52-rxresource-para-integracion-con-rxjs) · [05. Signals y Reactividad](manual/05-signals.md)
    * **Guía Oficial de Angular:** [angular.dev · Dependent state with `linkedSignal`](https://angular.dev/guide/signals/linked-signal) · [angular.dev · Router Query Parameters](https://angular.dev/guide/routing/common-router-tasks#getting-route-information)

---

## 1. El Componente Reutilizable `<app-pagination>` y `linkedSignal()`

Colocamos el componente de paginación dentro de `@shared/components/pagination/` porque lo reutilizaremos tanto en el **Storefront** (`HomePage`, `GenderPage`) como más adelante en el **Panel Administrativo** (`ProductsAdminPage`).

### 1.1. ¿Por qué `linkedSignal` y no un `signal` convencional?

El componente recibe desde su padre el número total de páginas (`pages`) y la página actual leída de la URL (`currentPage`). Además, queremos que al pulsar un botón de página responda inmediatamente en la interfaz (`activePage.set(page)`).

* Si usáramos un simple `activePage = signal(this.currentPage())`, **solo copiaría el valor inicial al crearse el componente**. Si más tarde el usuario cambia de categoría (`/gender/men` → `/gender/women`) o pulsa el botón *Atrás* del navegador y `currentPage()` vuelve a `1`, el botón resaltado se quedaría desincronizado.
* Con **`linkedSignal(this.currentPage)`**, Angular crea una señal **escribible** (`.set()` funciona) cuyo valor se **resetea automáticamente cada vez que cambia el `input` fuente `currentPage()`**.

=== "pagination.ts"
    ```typescript title="src/app/shared/components/pagination/pagination.ts" hl_lines="1 10-16"
    import { Component, computed, input, linkedSignal } from '@angular/core';
    import { RouterLink } from '@angular/router';

    @Component({
      selector: 'app-pagination',
      imports: [RouterLink],
      templateUrl: './pagination.html',
    })
    export class Pagination {
      pages = input(0);
      currentPage = input<number>(1);

      activePage = linkedSignal(this.currentPage); // (1)!

      getPagesList = computed(() => {
        return Array.from({ length: this.pages() }, (_, i) => i + 1); // (2)!
      });
    }
    ```

=== "pagination.html"
    ```html title="src/app/shared/components/pagination/pagination.html" hl_lines="7-9"
    <div class="join flex justify-center items-center my-8">
      @for (page of getPagesList(); track page) {
        <button
          class="join-item btn"
          [class.btn-primary]="page === activePage()"
          [routerLink]="[]"
          [queryParams]="{ page }"
          (click)="activePage.set(page)"
        >
          {{ page }}
        </button>
      }
    </div>
    ```

1. `linkedSignal(this.currentPage)` combina lo mejor de dos mundos: permite escritura local instantánea al hacer clic y sincronización reactiva automática cuando la URL cambia desde fuera.
2. Genera dinámicamente un array `[1, 2, ..., pages()]` para poder recorrerlo con `@for`.

!!! note "Detalle clave: `[routerLink]=\"[]\"`"
    Pasar un array vacío `[]` a `[routerLink]` indica al enrutador de Angular: *«mantén exactamente la ruta actual donde se encuentra el usuario (`/` o `/gender/men` o `/admin/products`) y modifica únicamente los `queryParams`»*. Gracias a este pequeño truco el componente `<app-pagination>` es **100% agnóstico de la ruta** en la que se inserte.

---

## 2. `PaginationService` Basado en `queryParamMap`

Extraemos la lectura de `?page=` a un servicio global en `@shared/components/pagination/pagination.service.ts` para no repetir lógica entre páginas y proteger nuestra app frente a valores manipulados manualmente en la barra de direcciones (por ejemplo `?page=hola`, `?page=-5` o `?page=0`).

=== "pagination.service.ts"
    ```typescript title="src/app/shared/components/pagination/pagination.service.ts" hl_lines="1 8-18"
    import { Service, inject } from '@angular/core';
    import { toSignal } from '@angular/core/rxjs-interop';
    import { ActivatedRoute } from '@angular/router';
    import { map } from 'rxjs';

    @Service()
    export class PaginationService {
      private activatedRoute = inject(ActivatedRoute);

      currentPage = toSignal(
        this.activatedRoute.queryParamMap.pipe(
          map((params) => (params.get('page') ? +params.get('page')! : 1)), // (1)!
          map((page) => (isNaN(page) ? 1 : page)), // (2)!
          map((page) => Math.max(1, page)), // (3)!
        ),
        {
          initialValue: 1, // (4)!
        },
      );
    }
    ```

1. Convierte el parámetro `page` (si existe) de `string` a `number` mediante el operador unario `+`. Si no existe en la URL, devuelve `1`.
2. Si alguien escribe `?page=abc`, `+page` evalúa a `NaN`: lo normalizamos de inmediato a `1`.
3. Garantizamos que nunca baje de `1` (evitando así enviar un `offset` negativo al backend si un usuario escribe `?page=-3`).
4. `initialValue: 1` asegura que `currentPage()` devuelva siempre `number` (nunca `number | undefined`) desde el primer instante de renderizado.

---

## 3. Integración de Paginación en `HomePage` y `GenderPage`

La API NestJS utiliza paginación basada en índice `0` (`offset`), mientras que nuestras URLs son amigables para humanos (`?page=1`, `?page=2`). Por lo tanto, restamos `1` a `currentPage()` dentro de `params`:

* Página `1` → `(1 - 1) * 9 = 0` (`offset=0`)
* Página `2` → `(2 - 1) * 9 = 9` (`offset=9`)

=== "home-page.ts"
    ```typescript title="src/app/store-front/pages/home-page/home-page.ts" hl_lines="5 7 15 19-24"
    import { Component, inject } from '@angular/core';
    import { rxResource } from '@angular/core/rxjs-interop';

    import { ProductCard } from '@products/components/product-card/product-card';
    import { ProductsService } from '@products/services/products.service';
    import { Pagination } from '@shared/components/pagination/pagination';
    import { PaginationService } from '@shared/components/pagination/pagination.service';

    @Component({
      selector: 'app-home-page',
      imports: [ProductCard, Pagination],
      templateUrl: './home-page.html',
    })
    export class HomePage {
      productsService = inject(ProductsService);
      paginationService = inject(PaginationService);

      productsResource = rxResource({
        params: () => ({ page: this.paginationService.currentPage() - 1 }), // (1)!
        stream: ({ params }) => {
          return this.productsService.getProducts({
            offset: params.page * 9,
          });
        },
      });
    }
    ```

=== "home-page.html"
    ```html title="src/app/store-front/pages/home-page/home-page.html" hl_lines="11-14"
    <h1 class="text-3xl font-bold font-montserrat mt-5">Todos los productos</h1>
    <h2 class="text-xl mb-5">Para todos los gustos</h2>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 mt-2 gap-3">
      @for (product of productsResource.value()?.products; track product.id) {
        <product-card [product]="product" />
      } @empty {
        <p class="col-span-full text-center text-base-content/60 py-10">No hay productos.</p>
      }
    </div>

    <app-pagination
      [pages]="productsResource.value()?.pages ?? 0"
      [currentPage]="paginationService.currentPage()"
    />
    ```

=== "gender-page.ts"
    ```typescript title="src/app/store-front/pages/gender-page/gender-page.ts" hl_lines="20-29"
    import { Component, inject } from '@angular/core';
    import { rxResource, toSignal } from '@angular/core/rxjs-interop';
    import { ActivatedRoute } from '@angular/router';
    import { map } from 'rxjs';

    import { ProductCard } from '@products/components/product-card/product-card';
    import { ProductsService } from '@products/services/products.service';
    import { Pagination } from '@shared/components/pagination/pagination';
    import { PaginationService } from '@shared/components/pagination/pagination.service';

    @Component({
      selector: 'app-gender-page',
      imports: [ProductCard, Pagination],
      templateUrl: './gender-page.html',
    })
    export class GenderPage {
      route = inject(ActivatedRoute);
      productsService = inject(ProductsService);
      paginationService = inject(PaginationService);

      gender = toSignal(this.route.params.pipe(map(({ gender }) => gender)));

      productsResource = rxResource({
        params: () => ({
          gender: this.gender(),
          page: this.paginationService.currentPage() - 1,
        }),
        stream: ({ params }) => {
          return this.productsService.getProducts({
            gender: params.gender,
            offset: params.page * 9,
          });
        },
      });
    }
    ```

=== "gender-page.html"
    ```html title="src/app/store-front/pages/gender-page/gender-page.html" hl_lines="13-16"
    <h1 class="text-3xl font-bold font-montserrat mt-5">
      Productos para <span class="text-accent">{{ gender() }}</span>
    </h1>
    <h2 class="text-xl mb-5">Para todos los gustos</h2>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 mt-2 gap-3">
      @for (product of productsResource.value()?.products; track product.id) {
        <product-card [product]="product" />
      } @empty {
        <p class="col-span-full text-center text-base-content/60 py-10">No hay productos.</p>
      }
    </div>

    <app-pagination
      [pages]="productsResource.value()?.pages ?? 0"
      [currentPage]="paginationService.currentPage()"
    />
    ```

1. Al combinar `gender` y `page` en `params` (en `GenderPage`), basta con que cambie cualquiera de las dos señales para que `rxResource` lance automáticamente la consulta actualizada.

---

## 4. Caché en Memoria de Doble Nivel en `ProductsService`

Cada vez que el usuario pasa de la página `1` a la `2` y regresa a la `1`, sin caché estaríamos descargando exactamente los mismos 9 productos una y otra vez. Implementamos **dos mapas independientes** dentro de `ProductsService`:

1. **`productsCache = new Map<string, ProductsResponse>()`:** almacena respuestas paginadas usando una **clave compuesta** `` `${limit}-${offset}-${gender}` `` (por ejemplo, `"9-0-"`, `"9-9-men"`).
2. **`productCache = new Map<string, Product>()`:** almacena productos individuales consultados por su `id` o `slug`.

=== "products.service.ts"
    ```typescript title="src/app/products/services/products.service.ts" hl_lines="3 18-19 24-34 38-46"
    import { Service, inject } from '@angular/core';
    import { HttpClient } from '@angular/common/http';
    import { Observable, of, tap } from 'rxjs';

    import { Product, ProductsResponse } from '@products/interfaces/product.interface';
    import { environment } from 'src/environments/environment';

    const baseUrl = environment.baseUrl;

    interface Options {
      limit?: number;
      offset?: number;
      gender?: string;
    }

    @Service()
    export class ProductsService {
      private http = inject(HttpClient);

      private productsCache = new Map<string, ProductsResponse>();
      private productCache = new Map<string, Product>();

      getProducts(options: Options): Observable<ProductsResponse> {
        const { limit = 9, offset = 0, gender = '' } = options;

        const key = `${limit}-${offset}-${gender}`; // (1)!
        if (this.productsCache.has(key)) {
          return of(this.productsCache.get(key)!); // (2)!
        }

        return this.http
          .get<ProductsResponse>(`${baseUrl}/products`, {
            params: { limit, offset, gender },
          })
          .pipe(
            tap((resp) => this.productsCache.set(key, resp)), // (3)!
          );
      }

      getProductByIdSlug(idSlug: string): Observable<Product> {
        if (this.productCache.has(idSlug)) {
          return of(this.productCache.get(idSlug)!);
        }

        return this.http
          .get<Product>(`${baseUrl}/products/${idSlug}`)
          .pipe(tap((product) => this.productCache.set(idSlug, product)));
      }
    }
    ```

1. Es **imprescindible** incluir los tres parámetros en la clave (`limit`, `offset` y `gender`). Si solo usáramos `offset`, al pasar de la página 1 de *Todos* a la página 1 de *Hombres* devolveríamos erróneamente los productos generales cacheados.
2. **`of(...)`** envuelve el objeto síncrono almacenado en memoria dentro de un `Observable` que emite y completa al instante, manteniendo exactamente el mismo contrato de retorno para `rxResource` (==0 peticiones HTTP==).
3. **`tap(...)`** guarda una referencia en caché como efecto secundario sin alterar el flujo recibido por el suscriptor.

!!! warning "Deuda técnica controlada: Invalidación de caché"
    Una caché que solo escribe y nunca se actualiza quedaría obsoleta cuando un administrador edite el precio o el título de un producto. En la **Sección 21** resolveremos exactamente esto mediante el método `updateProductCache()`, que sincroniza ambos `Map` al instante tras cada creación o actualización.

---

## 🧩 Tareas Prácticas para el Aula

### Tarea 1: Ocultar la barra de paginación cuando solo hay una página o está cargando
Modifica `pagination.html` para que si `pages() <= 1`, no se renderice el bloque `.join` (por ejemplo, una categoría con solo 4 artículos no necesita mostrar un único botón `[1]`).

??? success "Ver solución propuesta"
    ```html title="src/app/shared/components/pagination/pagination.html"
    @if (pages() > 1) {
      <div class="join flex justify-center items-center my-8">
        @for (page of getPagesList(); track page) {
          <button
            class="join-item btn"
            [class.btn-primary]="page === activePage()"
            [routerLink]="[]"
            [queryParams]="{ page }"
            (click)="activePage.set(page)"
          >
            {{ page }}
          </button>
        }
      </div>
    }
    ```

### Tarea 2: Comprobar la caché en DevTools (Pestaña *Network*)
1. Abre las herramientas de desarrollo (++f12++ → pestaña **Network** / **Red**, filtro **Fetch/XHR**).
2. Navega por las páginas `1 → 2 → 3 → 1 → 2`.
3. Verifica que se realizan únicamente **3 peticiones HTTP** en total (`offset=0`, `offset=9`, `offset=18`) y que al volver a la página `1` o `2` no aparece ninguna llamada nueva en red.

??? success "Ver resultado esperado"
    Al volver a una página ya visitada, `this.productsCache.has(key)` devuelve `true`, se retorna `of(this.productsCache.get(key)!)` en `< 1 ms` y el panel *Network* permanece completamente limpio.

---

## 📝 Autoevaluación rápida

??? question "1. ¿Qué diferencia práctica existe entre `signal(this.currentPage())` y `linkedSignal(this.currentPage)` en el componente `Pagination`?"
    `signal()` solo lee el valor inicial al instanciarse el componente y no vuelve a reaccionar si el `input` cambia después. `linkedSignal()` crea una señal escribible (puedes llamar a `.set(page)` al hacer clic) que además se sincroniza automáticamente cada vez que el `input` fuente (`currentPage`) emite un nuevo valor.

??? question "2. Si un usuario manipula la URL y escribe `/?page=-99` o `/?page=texto`, ¿qué envía `ProductsService` al backend?"
    Gracias al *pipeline* de `PaginationService` (`isNaN` y `Math.max(1, page)`), `currentPage()` se normaliza siempre a `1`, por lo que `offset` será `0` y la aplicación nunca enviará valores inválidos a NestJS.

??? question "3. ¿Por qué `ProductsService` envuelve el valor cacheado con `of(...)` en lugar de devolver directamente el objeto `Product`?"
    Porque la firma de `getProducts()` y `getProductByIdSlug()` exige devolver `Observable<ProductsResponse>` y `Observable<Product>` para que `rxResource({ stream })` pueda suscribirse de manera uniforme tanto si los datos vienen de red como si vienen de memoria.
