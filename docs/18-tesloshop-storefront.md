---
icon: lucide/shopping-bag
title: 18. TesloShop - Storefront y Catálogo
---

# Sección 18: TesloShop — Arquitectura Storefront, Tailwind v4, DaisyUI v5 y Catálogo

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-standalone">Standalone + Lazy Routes</span>
  <span class="badge badge-signals">rxResource · Signals</span>
  <span class="badge badge-pro">Tailwind v4 + DaisyUI v5</span>
</div>

Con **TesloShop** damos un salto cualitativo respecto a aplicaciones anteriores: construimos una **tienda de comercio electrónico real (*full-stack*)** con catálogo filtrable por género, detalle de producto con carrusel táctil, paginación y caché (Sección 19), autenticación JWT con interceptores y guards (Sección 20), panel administrativo CRUD (Sección 21) y subida múltiple de imágenes más despliegue en producción (Sección 22).

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `teslo-shop` (Tienda pública *Storefront*, galería de productos, detalle con carrusel Swiper y conexión al backend NestJS).
* **Stack Tecnológico (Angular 22):** Componentes *Standalone*, arquitectura **Zoneless**, rutas funcionales con `loadChildren`, servicios con `@Service()` e `inject()`, `HttpClient` con `withFetch()`, `rxResource({ params, stream })`, `toSignal()`, `viewChild.required()`, Pipe personalizado (`ProductImagePipe`), **Tailwind CSS v4 + DaisyUI v5**, tipografía personalizada (`Montserrat`) y librería externa **Swiper**.
* **Patrones Arquitectónicos:**
  * **Arquitectura orientada a funcionalidades (*Feature-Sliced*):** separación limpia en módulos `store-front`, `products`, `auth`, `admin-dashboard` y `shared`.
  * **TypeScript Path Aliases:** importaciones absolutas (`@products/*`, `@store-front/*`, `@shared/*`) para evitar rutas relativas frágiles (`../../../`).
* **Repositorios de Referencia Oficiales:**
  * Frontend (rama base de esta sección): [GitHub - DevTalles Angular TesloShop (`fin-seccion-18`)](https://github.com/DevTalles-corp/angular-tesloshop/tree/fin-seccion-18) *(actualizado en esta guía a **Angular 22**, Tailwind v4 y sintaxis sin sufijo `.component`)*.
  * Backend NestJS + PostgreSQL: [GitHub - Klerith Nest TesloShop (`complete-backend-paginated`)](https://github.com/Klerith/nest-teslo-shop/tree/complete-backend-paginated).

![Arquitectura modular de TesloShop con TypeScript Path Aliases y Backend NestJS en Docker](assets/images/tesloshop-arquitectura-modulos.svg)

!!! info "📖 Referencias Oficiales y Manual de Consulta"
    * **Manual de Referencia del Curso:** [09. Servicios y `@Service()`](manual/09-servicios.md#45-la-evolucion-moderna-service-novedad-angular-22-frente-a-injectable) · [10. `rxResource()` y RxJS](manual/10-http.md#52-rxresource-para-integracion-con-rxjs) · [11. Lazy Loading](manual/11-router.md#seccion-3-lazy-loading) · [06. Pipes Personalizados](manual/06-pipes.md#3-pipes-personalizados) · [14. `viewChild.required()`](manual/14-queries.md#nueva-sintaxis-con-signals-viewchildrequired-y-viewchild)
    * **Guía Oficial de Angular:** [angular.dev · Resource API](https://angular.dev/guide/signals/resource) · [angular.dev · Routing](https://angular.dev/guide/routing)
    * **UI y Librerías:** [Tailwind CSS v4 en Angular](https://tailwindcss.com/docs/guides/angular) · [DaisyUI v5](https://daisyui.com/docs/install/) · [Swiper Element](https://swiperjs.com/element)

---

## 1. Inicio del Proyecto, Tailwind CSS v4, DaisyUI v5 y Tipografía

### 1.1. Creación del proyecto base

Generamos una aplicación nueva en **Angular 22** (modo *Zoneless* por defecto, con CSS estándar y sin SSR):

```bash
ng new teslo-shop
# 1. Hoja de estilos: CSS
# 2. SSR / SSG: No (N)
cd teslo-shop
```

A continuación instalamos **Tailwind CSS v4**, el adaptador PostCSS y **DaisyUI v5** en un solo comando:

```bash
npm install tailwindcss @tailwindcss/postcss postcss daisyui@latest
```

Configuramos `.postcssrc.json` en la raíz del proyecto para que Angular procese Tailwind v4 automáticamente:

=== ".postcssrc.json"
    ```json title=".postcssrc.json"
    {
      "plugins": {
        "@tailwindcss/postcss": {}
      }
    }
    ```

### 1.2. Fuente local `Montserrat` y configuración CSS-first

Descargamos la fuente tipográfica (`MontserratAlternates-Medium.ttf`) y la colocamos dentro de `public/assets/fonts/`. Asimismo, si un producto no tiene imagen asignada, prepararemos un recurso de respaldo en `public/assets/images/no-image.jpg`.

En **Tailwind CSS v4 + DaisyUI v5** ya no existe el antiguo fichero `tailwind.config.js`: todo se configura directamente en `src/styles.css` mediante directivas CSS modernas:

=== "src/styles.css"
    ```css title="src/styles.css" hl_lines="1-12 18-24"
    @import "tailwindcss";
    @plugin "daisyui" {
      themes: night --default; /* (1)! */
    }

    @font-face {
      font-family: "Montserrat";
      src: url("/assets/fonts/MontserratAlternates-Medium.ttf") format("truetype"); /* (2)! */
      font-weight: 500;
      font-style: normal;
      font-display: swap;
    }

    @theme {
      --font-montserrat: "Montserrat", sans-serif; /* (3)! */
      --animate-fadeIn: fadeIn 0.3s ease-in-out;
    }

    @keyframes fadeIn {
      0% {
        opacity: 0;
      }
      100% {
        opacity: 1;
      }
    }
    ```

1. Activamos el tema oscuro elegante **`night`** de DaisyUI como tema por defecto en toda la aplicación.
2. En Angular moderno la carpeta `public/` se sirve desde la raíz `/`, por lo que `public/assets/fonts/...` se referencia como `/assets/fonts/...`.
3. Declarar `--font-montserrat` dentro de `@theme` habilita automáticamente la utilidad `font-montserrat` en cualquier clase HTML, y `--animate-fadeIn` genera la utilidad `animate-fadeIn`.

!!! note "Equivalencia respecto a los vídeos grabados con Tailwind v3"
    Si en los vídeos ves un archivo `tailwind.config.js` con `theme.extend.fontFamily`, `theme.extend.keyframes` y `daisyui: { themes: ['night'] }`, ten presente que en **Tailwind v4** esa sintaxis quedó reemplazada por los bloques `@theme` y `@plugin "daisyui"` en `src/styles.css`. Ambos producen exactamente las mismas clases (`font-montserrat` y `animate-fadeIn`).

---

## 2. Arquitectura Modular y TypeScript Path Aliases

Para evitar que las rutas de importación acaben pareciendo una escalera interminable (`../../../../products/services/products.service`), definimos **alias de ruta** en `tsconfig.json` antes de crear nuestros directorios.

### 2.1. Configuración de `tsconfig.json`

Añadimos `baseUrl` y el objeto `paths` dentro de `compilerOptions`:

=== "tsconfig.json"
    ```json title="tsconfig.json" hl_lines="4-12"
    {
      "compileOnSave": false,
      "compilerOptions": {
        "baseUrl": "./",
        "paths": {
          "@auth/*": ["./src/app/auth/*"],
          "@dashboard/*": ["./src/app/admin-dashboard/*"],
          "@products/*": ["./src/app/products/*"],
          "@shared/*": ["./src/app/shared/*"],
          "@store-front/*": ["./src/app/store-front/*"],
          "@utils/*": ["./src/app/utils/*"]
        },
        "strict": true
      }
    }
    ```

### 2.2. Estructura de carpetas de la Sección 18

Organizamos `src/app/` por módulos funcionales claros (siguiendo la convención de **Angular 22 sin sufijo `.component`**):

```text
src/
├── environments/
│   ├── environment.ts
│   └── environment.development.ts
└── app/
    ├── auth/                            # Interfaces base (User) — se ampliará en U20
    ├── products/
    │   ├── components/
    │   │   ├── product-card/            # product-card.ts / .html
    │   │   └── product-carousel/        # product-carousel.ts / .html / .css
    │   ├── interfaces/
    │   │   └── product.interface.ts
    │   ├── pipes/
    │   │   └── product-image.pipe.ts
    │   └── services/
    │       └── products.service.ts
    ├── shared/                          # Componentes e interceptores transversales
    ├── store-front/
    │   ├── components/
    │   │   └── front-navbar/            # front-navbar.ts / .html
    │   ├── layouts/
    │   │   └── store-front-layout/      # store-front-layout.ts / .html
    │   ├── pages/
    │   │   ├── home-page/               # home-page.ts / .html
    │   │   ├── gender-page/             # gender-page.ts / .html
    │   │   ├── product-page/            # product-page.ts / .html
    │   │   └── not-found-page/          # not-found-page.ts / .html
    │   └── store-front.routes.ts
    ├── app.config.ts
    ├── app.routes.ts
    ├── app.ts
    └── app.html
```

---

## 3. Enrutamiento Principal y Rutas del Storefront

### 3.1. `app.routes.ts` y `store-front.routes.ts`

El enrutador principal delega toda la parte pública en `store-front.routes.ts` mediante **carga perezosa (`loadChildren`)**. Dentro del *storefront*, `StoreFrontLayout` actúa como contenedor común (con la barra de navegación superior) y proyecta cada página en su `<router-outlet />`:

=== "src/app/app.routes.ts"
    ```typescript title="src/app/app.routes.ts"
    import { Routes } from '@angular/router';

    export const routes: Routes = [
      {
        path: '',
        loadChildren: () => import('./store-front/store-front.routes'), // (1)!
      },
    ];
    ```

=== "src/app/store-front/store-front.routes.ts"
    ```typescript title="src/app/store-front/store-front.routes.ts"
    import { Routes } from '@angular/router';
    import { StoreFrontLayout } from './layouts/store-front-layout/store-front-layout';
    import { HomePage } from './pages/home-page/home-page';
    import { GenderPage } from './pages/gender-page/gender-page';
    import { ProductPage } from './pages/product-page/product-page';
    import { NotFoundPage } from './pages/not-found-page/not-found-page';

    export const storeFrontRoutes: Routes = [
      {
        path: '',
        component: StoreFrontLayout,
        children: [
          {
            path: '',
            component: HomePage,
          },
          {
            path: 'gender/:gender',
            component: GenderPage,
          },
          {
            path: 'product/:idSlug',
            component: ProductPage,
          },
          {
            path: '**',
            component: NotFoundPage,
          },
        ],
      },
      {
        path: '**',
        redirectTo: '',
      },
    ];

    export default storeFrontRoutes;
    ```

1. Al exportar `export default storeFrontRoutes`, podemos omitir `.then(m => m.storeFrontRoutes)` en `loadChildren`.

### 3.2. `StoreFrontLayout` y `FrontNavbar`

Creamos el *layout* con el menú superior fijo y un contenedor centrado para las páginas hijas, junto a la barra de navegación `FrontNavbar` estilizada con DaisyUI (`navbar`, `btn`, `dropdown`, `routerLinkActive`):

=== "store-front-layout.ts"
    ```typescript title="src/app/store-front/layouts/store-front-layout/store-front-layout.ts"
    import { Component } from '@angular/core';
    import { RouterOutlet } from '@angular/router';
    import { FrontNavbar } from '@store-front/components/front-navbar/front-navbar';

    @Component({
      selector: 'app-store-front-layout',
      imports: [RouterOutlet, FrontNavbar],
      templateUrl: './store-front-layout.html',
    })
    export class StoreFrontLayout {}
    ```

=== "store-front-layout.html"
    ```html title="src/app/store-front/layouts/store-front-layout/store-front-layout.html"
    <front-navbar />

    <section class="container mx-auto px-4">
      <router-outlet />
    </section>
    ```

=== "front-navbar.ts"
    ```typescript title="src/app/store-front/components/front-navbar/front-navbar.ts"
    import { Component } from '@angular/core';
    import { RouterLink, RouterLinkActive } from '@angular/router';

    @Component({
      selector: 'front-navbar',
      imports: [RouterLink, RouterLinkActive],
      templateUrl: './front-navbar.html',
    })
    export class FrontNavbar {}
    ```

=== "front-navbar.html"
    ```html title="src/app/store-front/components/front-navbar/front-navbar.html"
    <div class="navbar bg-base-100 shadow-sm">
      <div class="navbar-start">
        <div class="dropdown">
          <div tabindex="0" role="button" class="btn btn-ghost lg:hidden">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-5 w-5"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h8m-8 6h16"
              />
            </svg>
          </div>
          <ul
            tabindex="0"
            class="menu menu-sm dropdown-content bg-base-100 rounded-box z-1 mt-3 w-52 p-2 shadow"
          >
            <li>
              <a routerLink="/gender/men" class="btn btn-ghost" routerLinkActive="text-secondary">
                Hombres
              </a>
            </li>
            <li>
              <a routerLink="/gender/women" class="btn btn-ghost" routerLinkActive="text-secondary">
                Mujeres
              </a>
            </li>
            <li>
              <a routerLink="/gender/kid" class="btn btn-ghost" routerLinkActive="text-secondary">
                Niños
              </a>
            </li>
          </ul>
        </div>

        <a routerLink="/" class="btn btn-ghost text-xl font-montserrat">
          Teslo <span class="text-secondary">| Shop</span>
        </a>
      </div>

      <div class="navbar-center hidden lg:flex">
        <ul class="menu menu-horizontal px-1">
          <li>
            <a routerLink="/gender/men" class="btn btn-ghost" routerLinkActive="text-secondary">
              Hombres
            </a>
          </li>
          <li>
            <a routerLink="/gender/women" class="btn btn-ghost" routerLinkActive="text-secondary">
              Mujeres
            </a>
          </li>
          <li>
            <a routerLink="/gender/kid" class="btn btn-ghost" routerLinkActive="text-secondary">
              Niños
            </a>
          </li>
        </ul>
      </div>

      <div class="navbar-end gap-4">
        <span class="badge badge-outline">Catálogo público</span>
      </div>
    </div>
    ```

!!! tip "Reserva de UI para las siguientes unidades"
    En la Sección 20 sustituiremos el área `navbar-end` por los botones dinámicos de **Iniciar sesión**, **Nombre de usuario / Cerrar sesión** y, en la Sección 21, el enlace condicional al **Panel Admin**.

---

## 4. Puesta en Marcha del Backend NestJS (Docker + PostgreSQL) y Entornos

Antes de consumir productos reales, levantamos en local la API REST de **TesloShop** con **Docker Desktop** y **Node.js**.

### 4.1. Pasos para levantar la API local

1. Clona el repositorio oficial del backend en la rama paginada:
   ```bash
   git clone -b complete-backend-paginated https://github.com/Klerith/nest-teslo-shop.git
   cd nest-teslo-shop
   ```
2. Crea el archivo `.env` a partir de `.env.template`:
   ```env
   STAGE=dev
   DB_PASSWORD=MySecr3tPassWord
   DB_NAME=TesloDB
   DB_HOST=localhost
   DB_PORT=5432
   DB_USERNAME=postgres

   PORT=3000
   HOST_API=http://localhost:3000/api
   JWT_SECRET=EsteEsMiSeedSecretoParaDesarrollo
   ```
3. Arranca PostgreSQL en Docker, instala dependencias y levanta el servidor NestJS:
   ```bash
   docker compose up -d
   npm install
   npm run start:dev
   ```
4. Carga los productos y usuarios de prueba ejecutando una petición `GET` a la semilla (desde el navegador, Postman o terminal):
   ```bash
   curl http://localhost:3000/api/seed
   ```

!!! warning "¡Cuidado con `/api/seed`!"
    Cada llamada a `/api/seed` vacía las tablas de productos y usuarios y vuelve a insertar los datos iniciales. Úsalo únicamente cuando quieras reiniciar la base de datos de pruebas.

### 4.2. Variables de entorno y `provideHttpClient(withFetch())`

Generamos los archivos de entorno con `ng generate environments` y configuramos `baseUrl`:

=== "environment.development.ts"
    ```typescript title="src/environments/environment.development.ts"
    export const environment = {
      baseUrl: 'http://localhost:3000/api',
    };
    ```

=== "environment.ts"
    ```typescript title="src/environments/environment.ts"
    export const environment = {
      baseUrl: 'http://localhost:3000/api', // (1)!
    };
    ```

1. En la **Sección 22** sustituiremos este valor por la URL real de Render antes de compilar para producción.

Y registramos `provideHttpClient(withFetch())` en `src/app/app.config.ts` (recuerda que **Angular 22 es Zoneless por defecto**, por lo que no añadimos `provideZoneChangeDetection`):

=== "src/app/app.config.ts"
    ```typescript title="src/app/app.config.ts" hl_lines="3 11"
    import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
    import { provideRouter } from '@angular/router';
    import { provideHttpClient, withFetch } from '@angular/common/http';

    import { routes } from './app.routes';

    export const appConfig: ApplicationConfig = {
      providers: [
        provideBrowserGlobalErrorListeners(),
        provideRouter(routes),
        provideHttpClient(withFetch()),
      ],
    };
    ```

---

## 5. Modelo de Datos y `ProductsService`

### 5.1. Interfaces `User`, `Product` y `ProductsResponse`

Definimos primero la interfaz `User` en `@auth/interfaces/user.interface.ts` (puesto que cada producto incluye el usuario que lo creó) y las interfaces de producto en `@products/interfaces/product.interface.ts`:

=== "user.interface.ts"
    ```typescript title="src/app/auth/interfaces/user.interface.ts"
    export interface User {
      id: string;
      email: string;
      fullName: string;
      isActive: boolean;
      roles: string[];
    }
    ```

=== "product.interface.ts"
    ```typescript title="src/app/products/interfaces/product.interface.ts"
    import { User } from '@auth/interfaces/user.interface';

    export interface ProductsResponse {
      count: number;
      pages: number;
      products: Product[];
    }

    export interface Product {
      id: string;
      title: string;
      price: number;
      description: string;
      slug: string;
      stock: number;
      sizes: Size[];
      gender: Gender;
      tags: string[];
      images: string[];
      user: User;
    }

    export enum Gender {
      Kid = 'kid',
      Men = 'men',
      Unisex = 'unisex',
      Women = 'women',
    }

    export enum Size {
      XS = 'XS',
      S = 'S',
      M = 'M',
      L = 'L',
      XL = 'XL',
      XXL = 'XXL',
    }
    ```

!!! tip "Mejora sobre el código original: Enum `Size` limpio"
    Al autogenerar interfaces desde JSON con herramientas externas suele aparecer un valor duplicado (`Xs = 'XS'` junto a `XS = 'XS'`). Dejar un único miembro `XS = 'XS'` evita ambigüedades en autocompletado y en formularios posteriores.

### 5.2. `ProductsService` con `@Service()`

Creamos el servicio encargado de consultar la lista paginada/filtrada (`GET /products`) y el detalle individual por ID o *slug* (`GET /products/:idSlug`):

=== "products.service.ts"
    ```typescript title="src/app/products/services/products.service.ts" hl_lines="1 8 15-26 28-30"
    import { Service, inject } from '@angular/core';
    import { HttpClient } from '@angular/common/http';
    import { Observable } from 'rxjs';

    import { Product, ProductsResponse } from '@products/interfaces/product.interface';
    import { environment } from 'src/environments/environment';

    const baseUrl = environment.baseUrl;

    interface Options {
      limit?: number;
      offset?: number;
      gender?: string;
    }

    @Service() // (1)!
    export class ProductsService {
      private http = inject(HttpClient);

      getProducts(options: Options): Observable<ProductsResponse> {
        const { limit = 9, offset = 0, gender = '' } = options;

        return this.http.get<ProductsResponse>(`${baseUrl}/products`, {
          params: { limit, offset, gender }, // (2)!
        });
      }

      getProductByIdSlug(idSlug: string): Observable<Product> {
        return this.http.get<Product>(`${baseUrl}/products/${idSlug}`);
      }
    }
    ```

1. En **Angular 22**, `@Service()` declara un servicio *singleton* global (`providedIn: 'root'`) equivalente al tradicional `@Injectable({ providedIn: 'root' })`, obligando además a utilizar `inject()` en lugar de parámetros en el constructor.
2. Pasar `params` como objeto en `HttpClient.get()` construye automáticamente la cadena de consulta (`?limit=9&offset=0&gender=men`) escapando caracteres especiales de forma segura.

---

## 6. Pipe `ProductImagePipe` y Tarjeta `ProductCard`

### 6.1. El Pipe `ProductImagePipe`

El backend devuelve únicamente el nombre del archivo de imagen (por ejemplo `1740113-00-A_0_2000.jpg`), no la URL completa. Además, un producto puede llegar con un array vacío `[]`, con `null` o con un `string` individual. Resolvemos todos estos casos de manera uniforme en un **Pipe personalizado**:

=== "product-image.pipe.ts"
    ```typescript title="src/app/products/pipes/product-image.pipe.ts"
    import { Pipe, PipeTransform } from '@angular/core';
    import { environment } from 'src/environments/environment';

    const baseUrl = environment.baseUrl;

    @Pipe({
      name: 'productImage',
    })
    export class ProductImagePipe implements PipeTransform {
      transform(value: null | string | string[]): string {
        if (value === null) {
          return './assets/images/no-image.jpg';
        }

        if (typeof value === 'string') {
          return `${baseUrl}/files/product/${value}`;
        }

        const image = value.at(0); // (1)!
        if (!image) {
          return './assets/images/no-image.jpg';
        }

        return `${baseUrl}/files/product/${image}`;
      }
    }
    ```

1. `value.at(0)` accede al primer elemento del array de imágenes de forma segura sin riesgo de excepción si llega vacío.

!!! info "Ampliación futura en la Sección 22"
    En la última unidad de TesloShop actualizaremos este Pipe para que también respete las previsualizaciones locales del navegador que empiezan por `blob:`.

### 6.2. Componente `ProductCard`

`ProductCard` recibe el producto obligatorio mediante `input.required<Product>()`, muestra la primera fotografía con `productImage`, recorta la descripción con `SlicePipe` y enlaza tanto la imagen como el título y «Ver producto» a `/product/:slug`:

=== "product-card.ts"
    ```typescript title="src/app/products/components/product-card/product-card.ts"
    import { SlicePipe } from '@angular/common';
    import { Component, input } from '@angular/core';
    import { RouterLink } from '@angular/router';
    import { Product } from '@products/interfaces/product.interface';
    import { ProductImagePipe } from '@products/pipes/product-image.pipe';

    @Component({
      selector: 'product-card',
      imports: [RouterLink, SlicePipe, ProductImagePipe],
      templateUrl: './product-card.html',
    })
    export class ProductCard {
      product = input.required<Product>();
    }
    ```

=== "product-card.html"
    ```html title="src/app/products/components/product-card/product-card.html"
    <div class="card bg-base-100 shadow-xl animate-fadeIn">
      <figure>
        <img
          [src]="product().images | productImage"
          [alt]="product().title"
          class="aspect-square w-full object-cover"
        />
      </figure>

      <div class="card-body">
        <h2
          class="card-title font-montserrat text-accent text-lg hover:underline cursor-pointer"
          [routerLink]="['/product', product().slug]"
        >
          {{ product().title }}
        </h2>

        <p>{{ product().description | slice: 0 : 70 }}...</p>

        <div class="card-actions justify-end">
          <a class="link link-accent" [routerLink]="['/product', product().slug]">
            Ver producto
          </a>
        </div>
      </div>
    </div>
    ```

---

## 7. Páginas del Storefront con `rxResource({ params, stream })`

### 7.1. `HomePage`

Carga los primeros productos usando `rxResource` con la sintaxis moderna de **Angular 22** (`params` y `stream`), y los dibuja en una cuadrícula *responsive* de 1, 2, 3 o 4 columnas:

=== "home-page.ts"
    ```typescript title="src/app/store-front/pages/home-page/home-page.ts" hl_lines="2 16-19"
    import { Component, inject } from '@angular/core';
    import { rxResource } from '@angular/core/rxjs-interop';
    import { ProductCard } from '@products/components/product-card/product-card';
    import { ProductsService } from '@products/services/products.service';

    @Component({
      selector: 'app-home-page',
      imports: [ProductCard],
      templateUrl: './home-page.html',
    })
    export class HomePage {
      productsService = inject(ProductsService);

      productsResource = rxResource({
        params: () => ({}),
        stream: () => {
          return this.productsService.getProducts({});
        },
      });
    }
    ```

=== "home-page.html"
    ```html title="src/app/store-front/pages/home-page/home-page.html"
    <h1 class="text-3xl font-bold font-montserrat mt-5">Todos los productos</h1>
    <h2 class="text-xl mb-5">Para todos los gustos</h2>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 mt-2 gap-3">
      @for (product of productsResource.value()?.products; track product.id) {
        <product-card [product]="product" />
      } @empty {
        <p class="col-span-full text-center text-base-content/60 py-10">
          No hay productos disponibles en este momento.
        </p>
      }
    </div>
    ```

### 7.2. `GenderPage`: Parámetro dinámico con `toSignal`

Cuando el usuario navega entre `/gender/men`, `/gender/women` y `/gender/kid`, Angular **reutiliza la misma instancia del componente** `GenderPage`. Si leyéramos `snapshot.params` solo una vez, la vista no reaccionaría al cambiar de categoría en la barra de navegación.

Por eso convertimos `activatedRoute.params` en una señal reactiva con **`toSignal`** y la conectamos al bloque `params` de `rxResource`:

=== "gender-page.ts"
    ```typescript title="src/app/store-front/pages/gender-page/gender-page.ts" hl_lines="2 16-24"
    import { Component, inject } from '@angular/core';
    import { rxResource, toSignal } from '@angular/core/rxjs-interop';
    import { ActivatedRoute } from '@angular/router';
    import { map } from 'rxjs';

    import { ProductCard } from '@products/components/product-card/product-card';
    import { ProductsService } from '@products/services/products.service';

    @Component({
      selector: 'app-gender-page',
      imports: [ProductCard],
      templateUrl: './gender-page.html',
    })
    export class GenderPage {
      route = inject(ActivatedRoute);
      productsService = inject(ProductsService);

      gender = toSignal(this.route.params.pipe(map(({ gender }) => gender))); // (1)!

      productsResource = rxResource({
        params: () => ({ gender: this.gender() }),
        stream: ({ params }) => {
          return this.productsService.getProducts({ gender: params.gender });
        },
      });
    }
    ```

=== "gender-page.html"
    ```html title="src/app/store-front/pages/gender-page/gender-page.html"
    <h1 class="text-3xl font-bold font-montserrat mt-5">
      Productos para <span class="text-accent">{{ gender() }}</span>
    </h1>
    <h2 class="text-xl mb-5">Para todos los gustos</h2>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 mt-2 gap-3">
      @for (product of productsResource.value()?.products; track product.id) {
        <product-card [product]="product" />
      } @empty {
        <p class="col-span-full text-center text-base-content/60 py-10">
          No se encontraron productos para esta categoría.
        </p>
      }
    </div>
    ```

1. Cada vez que cambia la URL a otro género, `gender()` emite el nuevo valor, `rxResource` cancela cualquier petición anterior y solicita automáticamente los productos filtrados.

### 7.3. `ProductPage`: Carga de detalle y manejo de estados

En la página de detalle leemos `productIdSlug` del *snapshot* de la ruta y renderizamos tres estados limpios con `@if`: carga (*spinner*), error (*not found*) y éxito (carrusel + ficha técnica):

=== "product-page.ts"
    ```typescript title="src/app/store-front/pages/product-page/product-page.ts"
    import { Component, inject } from '@angular/core';
    import { rxResource } from '@angular/core/rxjs-interop';
    import { ActivatedRoute } from '@angular/router';

    import { ProductCarousel } from '@products/components/product-carousel/product-carousel';
    import { ProductsService } from '@products/services/products.service';

    @Component({
      selector: 'app-product-page',
      imports: [ProductCarousel],
      templateUrl: './product-page.html',
    })
    export class ProductPage {
      activatedRoute = inject(ActivatedRoute);
      productsService = inject(ProductsService);

      productIdSlug = this.activatedRoute.snapshot.params['idSlug'];

      productResource = rxResource({
        params: () => ({ idSlug: this.productIdSlug }),
        stream: ({ params }) => {
          return this.productsService.getProductByIdSlug(params.idSlug);
        },
      });
    }
    ```

=== "product-page.html"
    ```html title="src/app/store-front/pages/product-page/product-page.html"
    @if (productResource.isLoading()) {
      <div class="flex justify-center items-center h-screen">
        <span class="loading loading-spinner loading-lg"></span>
      </div>
    }

    @if (productResource.error()) {
      <div class="alert alert-error mt-10">
        <span>No se pudo cargar el producto solicitado.</span>
      </div>
    }

    @if (productResource.hasValue()) {
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mt-8">
        <!-- Carrusel de imágenes -->
        <product-carousel [images]="productResource.value()!.images" />

        <!-- Información del producto -->
        <div>
          <h2 class="text-2xl font-bold font-montserrat">
            {{ productResource.value()!.title }}
          </h2>
          <div class="divider"></div>
          <p class="text-base-content/90 leading-relaxed">
            {{ productResource.value()!.description }}
          </p>
        </div>
      </div>
    }
    ```

---

## 8. Carrusel Interactivo con Swiper.js y `viewChild.required()`

Para ofrecer un visor de imágenes fluido con paginación, flechas y barra de desplazamiento instalamos **Swiper**:

```bash
npm install swiper
```

Como `Swiper` manipula directamente nodos del DOM, necesitamos obtener una referencia segura al `<div #swiperDiv>` de la plantilla mediante la función moderna basada en señales **`viewChild.required<ElementRef>('swiperDiv')`** (consulta el [Manual de Referencia: `viewChild.required()`](manual/14-queries.md#nueva-sintaxis-con-signals-viewchildrequired-y-viewchild)) e inicializar Swiper cuando el DOM ya esté pintado (`ngAfterViewInit`):

=== "product-carousel.ts"
    ```typescript title="src/app/products/components/product-carousel/product-carousel.ts" hl_lines="1-8 18 22-44"
    import { AfterViewInit, Component, ElementRef, input, viewChild } from '@angular/core';
    import Swiper from 'swiper';
    import { Navigation, Pagination } from 'swiper/modules';
    import 'swiper/css';
    import 'swiper/css/navigation';
    import 'swiper/css/pagination';

    import { ProductImagePipe } from '@products/pipes/product-image.pipe';

    @Component({
      selector: 'product-carousel',
      imports: [ProductImagePipe],
      templateUrl: './product-carousel.html',
      styles: `
        .swiper {
          width: 100%;
          height: 500px;
        }
      `,
    })
    export class ProductCarousel implements AfterViewInit {
      images = input.required<string[]>();
      swiperDiv = viewChild.required<ElementRef>('swiperDiv');

      ngAfterViewInit(): void {
        const element = this.swiperDiv().nativeElement;
        if (!element) return;

        new Swiper(element, {
          direction: 'horizontal',
          loop: true,
          modules: [Navigation, Pagination], // (1)!
          pagination: {
            el: '.swiper-pagination',
          },
          navigation: {
            nextEl: '.swiper-button-next',
            prevEl: '.swiper-button-prev',
          },
          scrollbar: {
            el: '.swiper-scrollbar',
          },
        });
      }
    }
    ```

=== "product-carousel.html"
    ```html title="src/app/products/components/product-carousel/product-carousel.html"
    <div class="swiper" #swiperDiv>
      <div class="swiper-wrapper">
        @for (image of images(); track $index) {
          <div class="swiper-slide">
            <img
              [src]="image | productImage"
              alt="Producto"
              class="w-full h-full object-cover animate-fadeIn rounded-xl"
            />
          </div>
        } @empty {
          <div class="swiper-slide">
            <img
              [src]="null | productImage"
              alt="Producto sin imagen"
              class="w-full h-full object-cover animate-fadeIn rounded-xl"
            />
          </div>
        }
      </div>

      <div class="swiper-pagination"></div>
      <div class="swiper-button-prev"></div>
      <div class="swiper-button-next"></div>
      <div class="swiper-scrollbar"></div>
    </div>
    ```

1. Swiper v11/v12 es modular (*tree-shakeable*): si no pasas `modules: [Navigation, Pagination]`, los botones de navegación y los puntos inferiores se renderizarán en el HTML pero no responderán al usuario.

---

## 🧩 Tareas Prácticas para el Aula

### Tarea 1: Implementar `NotFoundPage` y añadir soporte para el filtro `Unisex`
1. Crea un componente `NotFoundPage` con diseño DaisyUI (`hero`) y un botón para volver al catálogo principal (`/`).
2. Añade en `FrontNavbar` un nuevo enlace de navegación hacia `/gender/unisex` tanto en el menú móvil (*dropdown*) como en el menú de escritorio.

??? success "Ver solución propuesta"
    === "not-found-page.html"
        ```html title="src/app/store-front/pages/not-found-page/not-found-page.html"
        <div class="hero min-h-[70vh]">
          <div class="hero-content text-center">
            <div class="max-w-md">
              <h1 class="text-5xl font-bold font-montserrat text-error">404</h1>
              <p class="py-6 text-base-content/80">
                Lo sentimos, la página o producto que buscas no existe en TesloShop.
              </p>
              <a routerLink="/" class="btn btn-secondary">Volver a la tienda</a>
            </div>
          </div>
        </div>
        ```

    === "not-found-page.ts"
        ```typescript title="src/app/store-front/pages/not-found-page/not-found-page.ts"
        import { Component } from '@angular/core';
        import { RouterLink } from '@angular/router';

        @Component({
          selector: 'app-not-found-page',
          imports: [RouterLink],
          templateUrl: './not-found-page.html',
        })
        export class NotFoundPage {}
        ```

    Para el enlace `Unisex` en `front-navbar.html`:
    ```html
    <li>
      <a routerLink="/gender/unisex" class="btn btn-ghost" routerLinkActive="text-secondary">
        Unisex
      </a>
    </li>
    ```

### Tarea 2: Mostrar un indicador de carga (*skeleton*) en `HomePage`
Mientras `productsResource.isLoading()` sea `true`, muestra 8 tarjetas *skeleton* de DaisyUI para evitar saltos visuales (*Cumulative Layout Shift*).

??? success "Ver solución propuesta"
    ```html title="Fragmento en src/app/store-front/pages/home-page/home-page.html"
    @if (productsResource.isLoading()) {
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 mt-2 gap-3">
        @for (item of [1, 2, 3, 4, 5, 6, 7, 8]; track item) {
          <div class="flex flex-col gap-4">
            <div class="skeleton h-64 w-full"></div>
            <div class="skeleton h-4 w-3/4"></div>
            <div class="skeleton h-4 w-full"></div>
          </div>
        }
      </div>
    } @else {
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 mt-2 gap-3">
        @for (product of productsResource.value()?.products; track product.id) {
          <product-card [product]="product" />
        }
      </div>
    }
    ```

---

## 💡 Evolución Angular 22: Resumen de Buenas Prácticas

| Concepto | Enfoque Clásico (Angular ≤ 19) | Enfoque Moderno (Angular 22 en esta guía) |
| :--- | :--- | :--- |
| **Detección de cambios** | `provideZoneChangeDetection()` (`zone.js`) | **Zoneless por defecto** (sin `zone.js`) |
| **Estilos y Tailwind** | `tailwind.config.js` (v3) | **CSS-first** con `@theme` y `@plugin` (v4 + DaisyUI v5) |
| **Servicios** | `@Injectable({ providedIn: 'root' })` | **`@Service()`** con `inject()` obligatorio |
| **Recursos asíncronos** | `rxResource({ request, loader })` | **`rxResource({ params, stream })`** |
| **Nombres de ficheros** | `home-page.component.ts` | **`home-page.ts`** (sin sufijo `.component`) |

---

## 📝 Autoevaluación rápida

??? question "1. ¿Por qué en `GenderPage` usamos `toSignal(this.route.params)` en lugar de `this.route.snapshot.params['gender']`?"
    Porque al navegar de `/gender/men` a `/gender/women`, Angular reutiliza el componente `GenderPage` en memoria sin destruirlo ni volver a ejecutar su constructor. El *snapshot* mantendría siempre el primer valor (`men`), mientras que `toSignal` reacciona a cada cambio de la ruta y dispara automáticamente `rxResource`.

??? question "2. ¿Qué ventaja aportan los *TypeScript Path Aliases* en `tsconfig.json`?"
    Permiten escribir importaciones limpias e independientes de la profundidad de carpetas (`import { ProductsService } from '@products/services/products.service'`), facilitando refactorizar o mover componentes sin romper rutas relativas largas.

??? question "3. ¿Para qué sirve la propiedad `params` dentro de `this.http.get(..., { params })`?"
    Para construir parámetros *query string* en la URL (`?limit=9&offset=0&gender=men`) de manera tipada y segura sin concatenar cadenas manualmente.
