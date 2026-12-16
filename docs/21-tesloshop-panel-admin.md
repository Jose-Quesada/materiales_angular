---
icon: lucide/layout-dashboard
title: 21. TesloShop - Panel Admin y CRUD
---

# Sección 21: TesloShop — Panel Administrativo, CRUD Reactivo y Sincronización de Caché

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-pro">IsAdminGuard · RBAC</span>
  <span class="badge badge-signals">effect() · CRUD</span>
  <span class="badge badge-standalone">Reactive Forms + Cache Sync</span>
</div>

Una tienda electrónica solo está completa cuando los administradores disponen de un **panel de gestión protegido por rol (`admin`)** para consultar el inventario con densidad configurable, editar productos existentes, dar de alta artículos nuevos y propagar los cambios al instante en toda la aplicación sin invalidar innecesariamente la memoria caché.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `teslo-shop` (módulo `@dashboard`, *IsAdminGuard*, tabla paginada dinámica y editor CRUD completo de productos).
* **Stack Tecnológico (Angular 22):** `CanMatchFn` por rol (`isAdmin`), `CurrencyPipe`, `effect()`, `toSignal()`, `rxResource({ params, stream })`, `FormBuilder`, validadores de patrón (`slugPattern`), componente genérico `<form-error-label>`, `PATCH` / `POST` con `HttpClient`, `firstValueFrom()`, actualización inmutable de arrays en formularios.
* **Patrones Arquitectónicos:**
  * **Control de acceso basado en roles (RBAC):** protección en enrutamiento (`IsAdminGuard`) combinada con UI condicional en `FrontNavbar`.
  * **Patrón `'new'` unificado:** la misma página (`ProductAdminPage` + `ProductDetails`) sirve tanto para **crear** (`/admin/products/new` con `emptyProduct`) como para **editar** (`/admin/products/:uuid`).
  * **Sincronización dual de caché:** `updateProductCache()` actualiza simultáneamente el caché individual (`productCache`) y todas las páginas del caché listado (`productsCache`).
* **Código Fuente Base de Referencia:** [GitHub - DevTalles Angular TesloShop (`fin-seccion-21`)](https://github.com/DevTalles-corp/angular-tesloshop/tree/fin-seccion-21) *(mejorado con `offset` dinámico, tallas inmutables y sintaxis Angular 22)*.

![Flujo CRUD del Panel Administrativo de TesloShop con creación, edición y sincronización dual de caché](assets/images/tesloshop-admin-crud-cache.svg)

!!! info "📖 Referencias Oficiales y Manual de Consulta"
    * **Manual de Referencia del Curso:** [11. Route Guards Funcionales](manual/11-router.md#seccion-2-route-guards-guardias-funcionales-forma-moderna) · [05. `effect()` y efectos secundarios](manual/05-signals.md#effect) · [12. Validadores Personalizados](manual/12-formularios.md#validadores-personalizados)
    * **Guía Oficial de Angular:** [angular.dev · Effects](https://angular.dev/guide/signals/effect) · [angular.dev · Form Validation](https://angular.dev/guide/forms/form-validation)

---

## 1. Módulo `@dashboard`, `IsAdminGuard` y Acceso desde el Navbar

### 1.1. Guard de administrador (`IsAdminGuard`)

Protegemos toda la rama `/admin` comprobando primero el estado real de autenticación con `firstValueFrom(authService.checkStatus())` y verificando después `authService.isAdmin()` (`user()?.roles.includes('admin')`):

=== "is-admin.guard.ts"
    ```typescript title="src/app/auth/guards/is-admin.guard.ts"
    import { inject } from '@angular/core';
    import { CanMatchFn, Route, UrlSegment } from '@angular/router';
    import { firstValueFrom } from 'rxjs';
    import { AuthService } from '@auth/services/auth.service';

    export const IsAdminGuard: CanMatchFn = async (
      _route: Route,
      _segments: UrlSegment[],
    ) => {
      const authService = inject(AuthService);
      await firstValueFrom(authService.checkStatus()); // (1)!

      return authService.isAdmin(); // (2)!
    };
    ```

1. Esperamos a que `checkStatus()` resuelva si el usuario recargó el navegador directamente en `/admin/products`, evitando falsos negativos mientras la señal `_authStatus` aún vale `'checking'`.
2. Si devuelve `false`, `CanMatchFn` descarta la coincidencia y la ruta cae hacia el módulo público `store-front` (mostrando `NotFoundPage` sin revelar la existencia del panel interno).

### 1.2. Registro en `app.routes.ts` y `admin-dashboard.routes.ts`

=== "app.routes.ts"
    ```typescript title="src/app/app.routes.ts" hl_lines="3 10-14"
    import { Routes } from '@angular/router';
    import { NotAuthenticatedGuard } from '@auth/guards/not-authenticated.guard';
    import { IsAdminGuard } from '@auth/guards/is-admin.guard';

    export const routes: Routes = [
      {
        path: 'auth',
        loadChildren: () => import('./auth/auth.routes'),
        canMatch: [NotAuthenticatedGuard],
      },
      {
        path: 'admin',
        loadChildren: () => import('./admin-dashboard/admin-dashboard.routes'),
        canMatch: [IsAdminGuard],
      },
      {
        path: '',
        loadChildren: () => import('./store-front/store-front.routes'),
      },
    ];
    ```

=== "admin-dashboard.routes.ts"
    ```typescript title="src/app/admin-dashboard/admin-dashboard.routes.ts"
    import { Routes } from '@angular/router';
    import { AdminDashboardLayout } from './layouts/admin-dashboard-layout/admin-dashboard-layout';
    import { ProductsAdminPage } from './pages/products-admin-page/products-admin-page';
    import { ProductAdminPage } from './pages/product-admin-page/product-admin-page';

    export const adminDashboardRoutes: Routes = [
      {
        path: '',
        component: AdminDashboardLayout,
        children: [
          {
            path: 'products',
            component: ProductsAdminPage,
          },
          {
            path: 'products/:id',
            component: ProductAdminPage,
          },
          {
            path: '**',
            redirectTo: 'products',
          },
        ],
      },
    ];

    export default adminDashboardRoutes;
    ```

### 1.3. `AdminDashboardLayout` y acceso condicional en `FrontNavbar`

Añadimos un botón discreto en `FrontNavbar` visible únicamente cuando `authService.isAdmin()` es verdadero, y diseñamos `AdminDashboardLayout` con un menú lateral (*sidebar*) fijo para escritorio:

=== "front-navbar.html (botón Panel Admin)"
    ```html title="Fragmento navbar-end en src/app/store-front/components/front-navbar/front-navbar.html"
    <div class="navbar-end gap-4">
      @if (authService.isAdmin()) {
        <a routerLink="/admin" class="btn text-accent btn-ghost">Panel Admin</a>
      }

      @if (authService.authStatus() === 'authenticated') {
        <span class="btn btn-ghost pointer-events-none">
          {{ authService.user()?.fullName }}
        </span>
        <button class="btn btn-sm btn-error" (click)="authService.logout()">
          Salir
        </button>
      } @else if (authService.authStatus() === 'not-authenticated') {
        <a routerLink="/auth/login" class="btn btn-secondary">Iniciar sesión</a>
      } @else {
        <span class="btn btn-ghost btn-sm">Comprobando...</span>
      }
    </div>
    ```

=== "admin-dashboard-layout.ts"
    ```typescript title="src/app/admin-dashboard/layouts/admin-dashboard-layout/admin-dashboard-layout.ts"
    import { Component, computed, inject } from '@angular/core';
    import { Router, RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';
    import { AuthService } from '@auth/services/auth.service';

    @Component({
      selector: 'app-admin-dashboard-layout',
      imports: [RouterOutlet, RouterLink, RouterLinkActive],
      templateUrl: './admin-dashboard-layout.html',
    })
    export class AdminDashboardLayout {
      authService = inject(AuthService);
      router = inject(Router);

      user = computed(() => this.authService.user());

      logout() {
        this.authService.logout();
        this.router.navigateByUrl('/');
      }
    }
    ```

=== "admin-dashboard-layout.html"
    ```html title="src/app/admin-dashboard/layouts/admin-dashboard-layout/admin-dashboard-layout.html"
    <div class="min-h-screen flex flex-col lg:flex-row">
      <!-- Barra lateral izquierda -->
      <aside class="w-full lg:w-72 bg-base-200 border-b lg:border-b-0 lg:border-r border-base-300 p-5 flex flex-col justify-between">
        <div>
          <a routerLink="/" class="text-2xl font-montserrat font-bold block mb-1">
            Teslo <span class="text-secondary">| Admin</span>
          </a>
          <p class="text-xs text-base-content/60 mb-6">{{ user()?.fullName }}</p>

          <ul class="menu bg-base-100 rounded-box w-full gap-1">
            <li>
              <a routerLink="/admin/products" routerLinkActive="active font-bold">
                Productos
              </a>
            </li>
            <li>
              <a routerLink="/">Volver a la tienda</a>
            </li>
          </ul>
        </div>

        <button class="btn btn-outline btn-error btn-sm mt-6" (click)="logout()">
          Cerrar sesión
        </button>
      </aside>

      <!-- Área principal -->
      <main class="flex-1 p-6 overflow-x-auto">
        <router-outlet />
      </main>
    </div>
    ```

---

## 2. Listado Administrativo (`ProductsAdminPage` + `ProductTable`)

### 2.1. Componente presentacional `<product-table>`

Renderizamos el catálogo en formato tabular con miniatura (`ProductImagePipe`), enlace directo al formulario de edición, precio formateado con `CurrencyPipe` y un indicador visual de inventario según las unidades disponibles:

=== "product-table.ts"
    ```typescript title="src/app/products/components/product-table/product-table.ts"
    import { CurrencyPipe } from '@angular/common';
    import { Component, input } from '@angular/core';
    import { RouterLink } from '@angular/router';

    import { Product } from '@products/interfaces/product.interface';
    import { ProductImagePipe } from '@products/pipes/product-image.pipe';

    @Component({
      selector: 'product-table',
      imports: [ProductImagePipe, RouterLink, CurrencyPipe],
      templateUrl: './product-table.html',
    })
    export class ProductTable {
      products = input.required<Product[]>();
    }
    ```

=== "product-table.html"
    ```html title="src/app/products/components/product-table/product-table.html" hl_lines="25-33"
    <div class="overflow-x-auto">
      <table class="table">
        <thead>
          <tr>
            <th>Producto</th>
            <th>Precio</th>
            <th>Inventario</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          @for (product of products(); track product.id) {
            <tr>
              <td>
                <div class="flex items-center gap-3">
                  <div class="avatar">
                    <div class="mask mask-squircle h-12 w-12">
                      <img [src]="product.images | productImage" [alt]="product.title" />
                    </div>
                  </div>
                  <div>
                    <a
                      [routerLink]="['/admin/products', product.id]"
                      class="font-bold hover:text-accent transition-colors duration-200"
                    >
                      {{ product.title }}
                    </a>
                    <div class="text-sm opacity-60">{{ product.sizes.join(', ') }}</div>
                  </div>
                </div>
              </td>
              <td>{{ product.price | currency }}</td>
              <td>
                @if (product.stock <= 10) {
                  <span class="badge badge-error">{{ product.stock }}</span>
                } @else if (product.stock <= 20) {
                  <span class="badge badge-warning">{{ product.stock }}</span>
                } @else {
                  <span class="badge badge-success">{{ product.stock }}</span>
                }
              </td>
              <th>
                <a
                  [routerLink]="['/admin/products', product.id]"
                  class="btn btn-ghost text-accent btn-xs"
                >
                  Detalles
                </a>
              </th>
            </tr>
          }
        </tbody>
      </table>
    </div>
    ```

### 2.2. `ProductsAdminPage` con selector dinámico de registros por página

Permitimos elegir entre `10`, `20`, `50` o `100` filas por página mediante una señal `productsPerPage = signal(10)` conectada tanto a `limit` como al cálculo del `offset` en `rxResource`:

=== "products-admin-page.ts"
    ```typescript title="src/app/admin-dashboard/pages/products-admin-page/products-admin-page.ts" hl_lines="18 20-29"
    import { Component, inject, signal } from '@angular/core';
    import { rxResource } from '@angular/core/rxjs-interop';
    import { RouterLink } from '@angular/router';

    import { ProductTable } from '@products/components/product-table/product-table';
    import { ProductsService } from '@products/services/products.service';
    import { Pagination } from '@shared/components/pagination/pagination';
    import { PaginationService } from '@shared/components/pagination/pagination.service';

    @Component({
      selector: 'app-products-admin-page',
      imports: [ProductTable, Pagination, RouterLink],
      templateUrl: './products-admin-page.html',
    })
    export class ProductsAdminPage {
      productsService = inject(ProductsService);
      paginationService = inject(PaginationService);

      productsPerPage = signal(10);

      productsResource = rxResource({
        params: () => ({
          page: this.paginationService.currentPage() - 1,
          limit: this.productsPerPage(),
        }),
        stream: ({ params }) => {
          return this.productsService.getProducts({
            offset: params.page * params.limit, // (1)!
            limit: params.limit,
          });
        },
      });
    }
    ```

=== "products-admin-page.html"
    ```html title="src/app/admin-dashboard/pages/products-admin-page/products-admin-page.html"
    <h1 class="text-2xl font-bold font-montserrat">Listado de productos</h1>
    <h3 class="text-lg">
      Total de productos:
      <span class="text-accent">{{ productsResource.value()?.count }}</span>
    </h3>

    <div class="divider"></div>

    <div class="flex flex-wrap gap-3 items-center justify-between mb-6">
      <app-pagination
        [pages]="productsResource.value()?.pages ?? 0"
        [currentPage]="paginationService.currentPage()"
      />

      <div class="flex items-center gap-3">
        <select
          class="select select-bordered w-32"
          #selectPerPage
          (change)="productsPerPage.set(+selectPerPage.value)"
        >
          <option value="10">10</option>
          <option value="20">20</option>
          <option value="50">50</option>
          <option value="100">100</option>
        </select>

        <button class="btn btn-primary" routerLink="/admin/products/new">
          Nuevo producto
        </button>
      </div>
    </div>

    <product-table [products]="productsResource.value()?.products ?? []" />
    ```

1. **Corrección clave sobre el código original:** en el código base de los vídeos aparecía `offset: params.page * 9` fijo a pesar de poder cambiar el `limit` a 20, 50 o 100. Calcular `params.page * params.limit` garantiza que al cambiar de página no se solapen ni se salten productos.

---

## 3. Vista de Detalle/Creación (`ProductAdminPage`) y Patrón `'new'`

`ProductAdminPage` lee el parámetro `:id` de la ruta de manera reactiva con `toSignal` y delega en `ProductsService.getProductById(id)`. Si el usuario pulsa «Nuevo producto» (`/admin/products/new`), el servicio devuelve `of(emptyProduct)` sin disparar ninguna llamada HTTP innecesaria. Además, si alguien introduce un UUID inexistente y el recurso entra en error, un `effect()` redirige automáticamente al listado:

=== "product-admin-page.ts"
    ```typescript title="src/app/admin-dashboard/pages/product-admin-page/product-admin-page.ts" hl_lines="17-29 31-35"
    import { Component, effect, inject } from '@angular/core';
    import { rxResource, toSignal } from '@angular/core/rxjs-interop';
    import { ActivatedRoute, Router } from '@angular/router';
    import { map } from 'rxjs';

    import { ProductsService } from '@products/services/products.service';
    import { ProductDetails } from './product-details/product-details';

    @Component({
      selector: 'app-product-admin-page',
      imports: [ProductDetails],
      templateUrl: './product-admin-page.html',
    })
    export class ProductAdminPage {
      activatedRoute = inject(ActivatedRoute);
      router = inject(Router);
      productsService = inject(ProductsService);

      productId = toSignal(
        this.activatedRoute.params.pipe(map((params) => params['id'])),
      );

      productResource = rxResource({
        params: () => ({ id: this.productId() }),
        stream: ({ params }) => {
          return this.productsService.getProductById(params.id);
        },
      });

      redirectEffect = effect(() => {
        if (this.productResource.error()) {
          this.router.navigate(['/admin/products']);
        }
      });
    }
    ```

=== "product-admin-page.html"
    ```html title="src/app/admin-dashboard/pages/product-admin-page/product-admin-page.html"
    @if (productResource.isLoading()) {
      <div class="flex justify-center items-center h-screen">
        <span class="loading loading-spinner loading-lg"></span>
      </div>
    }

    @if (productResource.hasValue()) {
      <product-details [product]="productResource.value()!" />
    }
    ```

---

## 4. Formulario Reactivo `ProductDetails`, `FormUtils` y `<form-error-label>`

### 4.1. Utilidad `FormUtils` y componente `<form-error-label>`

Para evitar repetir bloques `@if (form.get('campo')?.errors ...)` en cada `<input>`, creamos una clase de utilidades `FormUtils` con la expresión regular de *slug* y la traducción centralizada de errores, junto a un componente reutilizable `<form-error-label>`:

=== "form-utils.ts"
    ```typescript title="src/app/utils/form-utils.ts"
    import { ValidationErrors } from '@angular/forms';

    export class FormUtils {
      static slugPattern = '^[a-z0-9_]+(?:-[a-z0-9_]+)*$'; // (1)!

      static getTextError(errors: ValidationErrors): string | null {
        for (const key of Object.keys(errors)) {
          switch (key) {
            case 'required':
              return 'Este campo es obligatorio.';
            case 'minlength':
              return `Mínimo de ${errors['minlength'].requiredLength} caracteres.`;
            case 'min':
              return `El valor mínimo permitido es ${errors['min'].min}.`;
            case 'pattern':
              return 'Formato no válido (usa minúsculas, números o guiones).';
            default:
              return `Error de validación (${key}).`;
          }
        }
        return null;
      }
    }
    ```

=== "form-error-label.ts"
    ```typescript title="src/app/shared/components/form-error-label/form-error-label.ts"
    import { Component, input } from '@angular/core';
    import { AbstractControl, ValidationErrors } from '@angular/forms';
    import { FormUtils } from '@utils/form-utils';

    @Component({
      selector: 'form-error-label',
      imports: [],
      templateUrl: './form-error-label.html',
    })
    export class FormErrorLabel {
      control = input.required<AbstractControl>();

      get errorMessage(): string | null {
        const errors: ValidationErrors = this.control().errors || {};
        return this.control().touched && Object.keys(errors).length > 0
          ? FormUtils.getTextError(errors)
          : null;
      }
    }
    ```

=== "form-error-label.html"
    ```html title="src/app/shared/components/form-error-label/form-error-label.html"
    @if (errorMessage) {
      <span class="text-error text-xs mt-1 block">{{ errorMessage }}</span>
    }
    ```

1. `slugPattern` valida identificadores amigables de URL como `mens_chill_crew_neck_sweatshirt` o `camiseta-teslo-2025`, rechazando espacios o mayúsculas.

### 4.2. Componente `ProductDetails`: tallas inmutables, género y guardado CRUD

En `ProductDetails` inicializamos el formulario dentro de `ngOnInit` convirtiendo el array `tags: string[]` en una cadena separada por comas (`tags.join(', ')`) para editarlo cómodamente en un `<input>`, y al enviar reconstruimos el array limpio (`.split(',')`).

!!! tip "Mejora de arquitectura: actualización inmutable en `onSizeClicked`"
    En lugar de mutar el array directamente con `.push()` y `.splice()`, generamos un nuevo array mediante `.filter()` o *spread* `[...currentSizes, size]`. Esto mantiene predecible el seguimiento reactivo y respeta la inmutabilidad por defecto.

=== "product-details.ts"
    ```typescript title="src/app/admin-dashboard/pages/product-admin-page/product-details/product-details.ts" hl_lines="30-42 54-69 75-103"
    import { Component, OnInit, inject, input, signal } from '@angular/core';
    import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
    import { Router } from '@angular/router';
    import { firstValueFrom } from 'rxjs';

    import { ProductCarousel } from '@products/components/product-carousel/product-carousel';
    import { Gender, Product, Size } from '@products/interfaces/product.interface';
    import { ProductsService } from '@products/services/products.service';
    import { FormErrorLabel } from '@shared/components/form-error-label/form-error-label';
    import { FormUtils } from '@utils/form-utils';

    @Component({
      selector: 'product-details',
      imports: [ProductCarousel, ReactiveFormsModule, FormErrorLabel],
      templateUrl: './product-details.html',
    })
    export class ProductDetails implements OnInit {
      product = input.required<Product>();

      router = inject(Router);
      fb = inject(FormBuilder);
      productsService = inject(ProductsService);

      wasSaved = signal(false);

      sizes: Size[] = [Size.XS, Size.S, Size.M, Size.L, Size.XL, Size.XXL];
      genders: { label: string; value: Gender; activeClass: string }[] = [
        { label: 'Masculino', value: Gender.Men, activeClass: 'btn-primary' },
        { label: 'Femenino', value: Gender.Women, activeClass: 'btn-accent' },
        { label: 'Infantil', value: Gender.Kid, activeClass: 'btn-warning' },
        { label: 'Unisex', value: Gender.Unisex, activeClass: 'btn-secondary' },
      ];

      productForm = this.fb.group({
        title: ['', Validators.required],
        description: ['', Validators.required],
        slug: ['', [Validators.required, Validators.pattern(FormUtils.slugPattern)]],
        price: [0, [Validators.required, Validators.min(0)]],
        stock: [0, [Validators.required, Validators.min(0)]],
        sizes: [[] as Size[]],
        images: [[] as string[]],
        tags: [''],
        gender: [Gender.Men, [Validators.required]],
      });

      ngOnInit(): void {
        this.setFormValue(this.product());
      }

      setFormValue(formLike: Partial<Product>) {
        this.productForm.reset(formLike as any);
        this.productForm.patchValue({ tags: formLike.tags?.join(', ') ?? '' });
      }

      onSizeClicked(size: Size) {
        const currentSizes = this.productForm.value.sizes ?? [];
        const updatedSizes = currentSizes.includes(size)
          ? currentSizes.filter((s) => s !== size)
          : [...currentSizes, size];

        this.productForm.patchValue({ sizes: updatedSizes });
      }

      setGender(gender: Gender) {
        this.productForm.patchValue({ gender });
      }

      async onSubmit() {
        this.productForm.markAllAsTouched();
        if (this.productForm.invalid) return;

        const formValue = this.productForm.value;
        const productLike: Partial<Product> = {
          ...(formValue as any),
          tags:
            formValue.tags
              ?.toLowerCase()
              .split(',')
              .map((tag) => tag.trim())
              .filter(Boolean) ?? [],
        };

        if (this.product().id === 'new') {
          const product = await firstValueFrom(
            this.productsService.createProduct(productLike),
          );
          this.router.navigate(['/admin/products', product.id]); // (1)!
        } else {
          await firstValueFrom(
            this.productsService.updateProduct(this.product().id, productLike),
          );
        }

        this.wasSaved.set(true);
        setTimeout(() => this.wasSaved.set(false), 3000);
      }
    }
    ```

=== "product-details.html"
    ```html title="src/app/admin-dashboard/pages/product-admin-page/product-details/product-details.html"
    <h1 class="text-2xl font-bold font-montserrat">{{ product().title || 'Nuevo producto' }}</h1>
    <div class="divider"></div>

    <form [formGroup]="productForm" (ngSubmit)="onSubmit()" class="grid grid-cols-1 sm:grid-cols-2 gap-6">
      <!-- Columna izquierda: datos generales -->
      <div class="flex flex-col gap-3">
        <h2 class="text-xl font-bold">Datos generales</h2>

        <div>
          <input
            type="text"
            placeholder="Título del producto"
            class="input input-bordered w-full"
            formControlName="title"
          />
          <form-error-label [control]="productForm.get('title')!" />
        </div>

        <div>
          <input
            type="text"
            placeholder="Slug (url amigable)"
            class="input input-bordered w-full"
            formControlName="slug"
          />
          <form-error-label [control]="productForm.get('slug')!" />
        </div>

        <div>
          <textarea
            class="textarea textarea-bordered w-full"
            placeholder="Descripción"
            rows="5"
            formControlName="description"
          ></textarea>
          <form-error-label [control]="productForm.get('description')!" />
        </div>

        <h2 class="text-xl font-bold mt-2">Datos de venta</h2>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <input
              type="number"
              placeholder="Precio"
              class="input input-bordered w-full"
              formControlName="price"
            />
            <form-error-label [control]="productForm.get('price')!" />
          </div>

          <div>
            <input
              type="number"
              placeholder="Inventario"
              class="input input-bordered w-full"
              formControlName="stock"
            />
            <form-error-label [control]="productForm.get('stock')!" />
          </div>
        </div>

        <input
          type="text"
          placeholder="Etiquetas separadas por coma"
          class="input input-bordered w-full"
          formControlName="tags"
        />

        <!-- Botones de género -->
        <div class="grid grid-cols-4 gap-2">
          @for (item of genders; track item.value) {
            <button
              type="button"
              class="btn btn-sm"
              [class]="productForm.value.gender === item.value ? item.activeClass : 'btn-outline'"
              (click)="setGender(item.value)"
            >
              {{ item.label }}
            </button>
          }
        </div>

        <!-- Botones de tallas -->
        <div class="grid grid-cols-6 gap-2">
          @for (size of sizes; track size) {
            <button
              type="button"
              class="btn btn-sm"
              [class.btn-secondary]="productForm.value.sizes?.includes(size)"
              (click)="onSizeClicked(size)"
            >
              {{ size }}
            </button>
          }
        </div>
      </div>

      <!-- Columna derecha: carrusel y botón de guardado -->
      <div class="flex flex-col gap-4">
        <div class="flex justify-end">
          <button class="btn btn-secondary w-full sm:w-auto" type="submit">
            Guardar cambios
          </button>
        </div>

        <product-carousel [images]="product().images" />
      </div>
    </form>

    @if (wasSaved()) {
      <div class="alert alert-success fixed bottom-5 right-5 w-80 animate-fadeIn shadow-xl">
        <span>Datos actualizados correctamente.</span>
      </div>
    }
    ```

1. Tras crear un producto nuevo, el backend devuelve el UUID asignado; navegamos de inmediato a `/admin/products/:id` para continuar editándolo si se desea sin volver a crear duplicados al pulsar otra vez *Guardar*.

---

## 5. Métodos CRUD y Sincronización Dual de Caché en `ProductsService`

Completamos `ProductsService` con `getProductById`, `updateProduct`, `createProduct` y el método estrella `updateProductCache(product)` que mantiene sincronizados **tanto el detalle individual como todas las listas paginadas cacheadas en `productsCache`**:

=== "products.service.ts (ampliación CRUD + caché)"
    ```typescript title="src/app/products/services/products.service.ts" hl_lines="1-20 40-75"
    const emptyProduct: Product = {
      id: 'new',
      title: '',
      price: 0,
      description: '',
      slug: '',
      stock: 0,
      sizes: [],
      gender: Gender.Men,
      tags: [],
      images: [],
      user: {} as User,
    };

    // ... dentro de @Service() export class ProductsService:

      getProductById(id: string): Observable<Product> {
        if (id === 'new') {
          return of(emptyProduct);
        }

        if (this.productCache.has(id)) {
          return of(this.productCache.get(id)!);
        }

        return this.http
          .get<Product>(`${baseUrl}/products/${id}`)
          .pipe(tap((product) => this.productCache.set(id, product)));
      }

      updateProduct(id: string, productLike: Partial<Product>): Observable<Product> {
        return this.http
          .patch<Product>(`${baseUrl}/products/${id}`, productLike)
          .pipe(tap((product) => this.updateProductCache(product)));
      }

      createProduct(productLike: Partial<Product>): Observable<Product> {
        return this.http
          .post<Product>(`${baseUrl}/products`, productLike)
          .pipe(tap((product) => this.updateProductCache(product)));
      }

      updateProductCache(product: Product) {
        const productId = product.id;

        // 1. Actualizar caché individual
        this.productCache.set(productId, product);

        // 2. Actualizar todas las páginas del listado que contengan este producto
        this.productsCache.forEach((productResponse) => {
          productResponse.products = productResponse.products.map((currentProduct) =>
            currentProduct.id === productId ? product : currentProduct,
          );
        });
      }
    ```

!!! warning "¿Qué ocurre al crear un producto nuevo con `productsCache`?"
    `updateProductCache()` reemplaza productos ya existentes dentro de las páginas cacheadas; sin embargo, al **crear** un artículo completamente nuevo (`POST /products`), las listas cacheadas todavía no contienen ese UUID nuevo (ni el nuevo total `count`). Una buena práctica habitual tras `createProduct()` es limpiar `this.productsCache.clear()` para forzar que el próximo listado refleje el nuevo producto y el recuento actualizado.

---

## 🧩 Tareas Prácticas para el Aula

### Tarea 1: Limpiar `productsCache` cuando se crea un producto nuevo
Modifica `createProduct()` en `ProductsService` para que, tras añadir el nuevo producto a `productCache`, limpie `this.productsCache.clear()` y así la tabla administrativa muestre inmediatamente el artículo recién creado al volver al listado.

??? success "Ver solución propuesta"
    ```typescript title="Fragmento en src/app/products/services/products.service.ts"
    createProduct(productLike: Partial<Product>): Observable<Product> {
      return this.http.post<Product>(`${baseUrl}/products`, productLike).pipe(
        tap((product) => {
          this.productsCache.clear();
          this.productCache.set(product.id, product);
        }),
      );
    }
    ```

### Tarea 2: Mostrar un aviso si el formulario tiene errores al intentar enviar
Mejora `onSubmit()` en `ProductDetails` añadiendo una señal `hasValidationError = signal(false)` que muestre un *toast* de advertencia en pantalla durante 2 segundos si el usuario pulsa **Guardar cambios** con campos inválidos.

??? success "Ver solución propuesta"
    ```typescript
    // En product-details.ts
    hasValidationError = signal(false);

    async onSubmit() {
      this.productForm.markAllAsTouched();
      if (this.productForm.invalid) {
        this.hasValidationError.set(true);
        setTimeout(() => this.hasValidationError.set(false), 2000);
        return;
      }
      // ... resto del envío
    }
    ```
    ```html
    <!-- En product-details.html -->
    @if (hasValidationError()) {
      <div class="alert alert-warning fixed bottom-5 right-5 w-80 animate-fadeIn shadow-xl">
        <span>Revisa los campos marcados en rojo antes de guardar.</span>
      </div>
    }
    ```

---

## 📝 Autoevaluación rápida

??? question "1. ¿Por qué `IsAdminGuard` llama a `await firstValueFrom(authService.checkStatus())` antes de consultar `authService.isAdmin()`?"
    Porque si un administrador recarga el navegador directamente en `/admin/products`, al principio el estado de sesión aún está en `'checking'`. Esperar a que `checkStatus()` complete garantiza que `user()` ya contenga los roles reales devueltos por el servidor.

??? question "2. ¿Qué ventaja tiene devolver `of(emptyProduct)` cuando `id === 'new'` en `ProductsService.getProductById()`?"
    Permite reutilizar exactamente el mismo componente de formulario (`ProductAdminPage` + `ProductDetails`) para creación y edición, evitando duplicar formularios y sin realizar una petición HTTP inútil contra `/products/new`.

??? question "3. ¿Por qué añadimos `this.productForm.markAllAsTouched()` al comienzo de `onSubmit()`?"
    Porque `<form-error-label>` muestra errores únicamente cuando el control ha sido tocado (`touched`). Si el usuario pulsa el botón *Guardar* directamente sin haber entrado en un campo obligatorio, `markAllAsTouched()` fuerza la aparición inmediata de todos los mensajes pendientes.
