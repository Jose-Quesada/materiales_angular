---
icon: lucide/cloud-upload
title: 22. TesloShop - Subida de Imágenes y Despliegue
---

# Sección 22: TesloShop — Subida Múltiple de Imágenes (`forkJoin` + `switchMap`) y Despliegue Full-Stack

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-pro">FormData · forkJoin</span>
  <span class="badge badge-signals">switchMap · OnChanges</span>
  <span class="badge badge-warning">Neon · Render · Netlify</span>
</div>

Culminamos **TesloShop** incorporando la gestión completa de ficheros binarios desde el navegador —con previsualización instantánea en memoria (`blob:`) antes de subir nada al servidor— y publicando los tres pilares de la aplicación en entornos reales de producción: **Neon.tech** (PostgreSQL), **Render** (Backend NestJS en Docker) y **Netlify** (Frontend Angular compilado).

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `teslo-shop` (subida paralela de imágenes en `@products` + `@dashboard` y puesta en producción).
* **Stack Tecnológico (Angular 22):** `FileList`, `URL.createObjectURL()`, `URL.revokeObjectURL()`, `DestroyRef`, `OnChanges` + `SimpleChanges`, `FormData`, `forkJoin()`, `switchMap()`, `ng build`, `withHashLocation()` frente a `_redirects`.
* **Patrones Arquitectónicos:**
  * **Previsualización optimista local (`blob:`):** el administrador ve cómo quedarán las fotos en el carrusel antes de confirmar el guardado.
  * **Orquestación paralela + secuencial (`forkJoin` → `switchMap`):** subimos todas las imágenes simultáneamente y, solo cuando el servidor devuelve sus nombres definitivos, lanzamos el `PATCH` o `POST` del producto.
* **Código Fuente Base de Referencia:** [GitHub - DevTalles Angular TesloShop (`fin-seccion-22`)](https://github.com/DevTalles-corp/angular-tesloshop/tree/fin-seccion-22) *(mejorado en Angular 22 con subida en creación de producto y limpieza de URLs `blob:`)*.

![Pipeline de subida múltiple de imágenes con FormData y forkJoin, y arquitectura de despliegue en Neon, Render y Netlify](assets/images/tesloshop-upload-despliegue.svg)

!!! info "📖 Referencias Oficiales y Manual de Consulta"
    * **Manual de Referencia del Curso:** [14. Queries del DOM (`viewChild`)](manual/14-queries.md#viewchild) · [06. Pipes Personalizados](manual/06-pipes.md#3-pipes-personalizados)
    * **Documentación Oficial:** [angular.dev · Deployment](https://angular.dev/tools/cli/deployment) · [RxJS · `forkJoin`](https://rxjs.dev/api/index/function/forkJoin) · [RxJS · `switchMap`](https://rxjs.dev/api/index/function/switchMap)

---

## 1. Selección de Archivos y Vista Previa Local Instantánea (`blob:`)

Cuando el administrador selecciona fotografías desde su ordenador, **no las subimos de inmediato** al servidor (si luego cancela o no guarda, dejaríamos archivos huérfanos en el disco del backend). En su lugar:

1. Guardamos la referencia binaria real en `imageFileList?: FileList`.
2. Generamos URLs temporales locales con `URL.createObjectURL(file)` y las almacenamos en `tempImages = signal<string[]>([])`.
3. Combinamos las imágenes actuales del producto con las temporales mediante una señal `computed()` para alimentar el carrusel en tiempo real.

=== "product-details.html (zona derecha con input file)"
    ```html title="Fragmento en src/app/admin-dashboard/pages/product-admin-page/product-details/product-details.html" hl_lines="10-28"
    <!-- Columna derecha: acciones, carrusel y selector de imágenes -->
    <div class="flex flex-col gap-4">
      <div class="flex justify-end">
        <button class="btn btn-secondary w-full sm:w-auto" type="submit">
          Guardar cambios
        </button>
      </div>

      <product-carousel [images]="imagesToCarousel()" />

      <input
        type="file"
        multiple
        accept="image/*"
        class="file-input file-input-bordered w-full mt-2"
        (change)="onFilesChanged($event)"
      />

      <!-- Miniaturas de las imágenes temporales pendientes de subir -->
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 mt-2">
        @for (image of tempImages(); track image) {
          <img
            [src]="image"
            alt="Vista previa temporal"
            class="w-full h-28 object-cover rounded-xl border border-secondary/40"
          />
        }
      </div>
    </div>
    ```

=== "product-details.ts (onFilesChanged, imagesToCarousel y limpieza)"
    ```typescript title="Ampliación en src/app/admin-dashboard/pages/product-admin-page/product-details/product-details.ts" hl_lines="25-26 28-31 46-66"
    // ... imports adicionales: DestroyRef, computed
    import { Component, DestroyRef, OnInit, computed, inject, input, signal } from '@angular/core';

    export class ProductDetails implements OnInit {
      // ... inyecciones previas
      private destroyRef = inject(DestroyRef);

      imageFileList: FileList | undefined = undefined;
      tempImages = signal<string[]>([]);

      imagesToCarousel = computed(() => {
        return [...this.product().images, ...this.tempImages()];
      });

      constructor() {
        this.destroyRef.onDestroy(() => {
          this.revokeTempImages(); // (1)!
        });
      }

      private revokeTempImages() {
        this.tempImages().forEach((url) => URL.revokeObjectURL(url));
      }

      onFilesChanged(event: Event) {
        this.revokeTempImages();

        const fileList = (event.target as HTMLInputElement).files;
        this.imageFileList = fileList ?? undefined;

        const imageUrls = Array.from(fileList ?? []).map((file) =>
          URL.createObjectURL(file),
        );

        this.tempImages.set(imageUrls);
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
            this.productsService.createProduct(productLike, this.imageFileList),
          );
          this.router.navigate(['/admin/products', product.id]);
        } else {
          await firstValueFrom(
            this.productsService.updateProduct(
              this.product().id,
              productLike,
              this.imageFileList,
            ),
          );
        }

        // Limpiar temporales tras confirmar la subida para evitar duplicados
        this.revokeTempImages();
        this.tempImages.set([]);
        this.imageFileList = undefined;

        this.wasSaved.set(true);
        setTimeout(() => this.wasSaved.set(false), 3000);
      }
    }
    ```

1. **Buena práctica de gestión de memoria:** cada llamada a `URL.createObjectURL()` reserva un puntero temporal en la RAM del navegador mientras viva la pestaña. Liberarlos con `URL.revokeObjectURL()` al cambiar la selección, tras guardar o al destruir el componente evita fugas de memoria.

---

## 2. Actualización de `ProductImagePipe` para Soportar `blob:`

El carrusel `ProductCarousel` pasa cada URL por `productImage`. Si llega una vista previa local (`blob:http://localhost:4200/...`), el Pipe **no debe anteponer** `${baseUrl}/files/product/`:

=== "product-image.pipe.ts"
    ```typescript title="src/app/products/pipes/product-image.pipe.ts" hl_lines="15-17"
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

        if (typeof value === 'string' && value.startsWith('blob:')) {
          return value; // (1)!
        }

        if (typeof value === 'string') {
          return `${baseUrl}/files/product/${value}`;
        }

        const image = value.at(0);
        if (!image) {
          return './assets/images/no-image.jpg';
        }

        return `${baseUrl}/files/product/${image}`;
      }
    }
    ```

1. Esta comprobación respeta las URLs locales en memoria para que `<img>` las renderice directamente sin pasar por el servidor.

---

## 3. Reinicialización Limpia de Swiper en `ProductCarousel` (`OnChanges`)

Cuando añadimos fotografías temporales a `imagesToCarousel()`, el `input` `images()` de `<product-carousel>` cambia dinámicamente. Como **Swiper** manipula el DOM fuera de Angular, ocurre un fallo clásico: si no destruimos y reinicializamos la instancia al cambiar el `input`, las nuevas diapositivas no se registran o aparecen puntos duplicados en `.swiper-pagination`.

Implementamos `OnChanges` para limpiar el contenedor `.swiper-pagination` y recrear la instancia `Swiper` en el siguiente ciclo de renderizado:

=== "product-carousel.ts"
    ```typescript title="src/app/products/components/product-carousel/product-carousel.ts" hl_lines="1-8 25-44 46-66"
    import {
      AfterViewInit,
      Component,
      ElementRef,
      OnChanges,
      SimpleChanges,
      input,
      viewChild,
    } from '@angular/core';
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
    export class ProductCarousel implements AfterViewInit, OnChanges {
      images = input.required<string[]>();
      swiperDiv = viewChild.required<ElementRef>('swiperDiv');
      swiper: Swiper | undefined = undefined;

      ngOnChanges(changes: SimpleChanges): void {
        if (changes['images']?.firstChange) {
          return; // (1)!
        }

        if (!this.swiper) return;

        this.swiper.destroy(true, true);

        const paginationEl: HTMLDivElement | null =
          this.swiperDiv().nativeElement?.querySelector('.swiper-pagination');
        if (paginationEl) {
          paginationEl.innerHTML = ''; // (2)!
        }

        setTimeout(() => {
          this.swiperInit(); // (3)!
        }, 100);
      }

      ngAfterViewInit(): void {
        this.swiperInit();
      }

      swiperInit() {
        const element = this.swiperDiv().nativeElement;
        if (!element) return;

        this.swiper = new Swiper(element, {
          direction: 'horizontal',
          loop: true,
          modules: [Navigation, Pagination],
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

1. En el primer cambio (`firstChange`) aún no existe la vista DOM; de la primera inicialización se encarga `ngAfterViewInit()`.
2. Vaciar `paginationEl.innerHTML` evita que queden puntos residuales de la instancia destruida.
3. Esperamos un breve margen para que Angular termine de insertar los nuevos nodos `.swiper-slide` generados por `@for` antes de inicializar Swiper.

---

## 4. Subida Múltiple Paralela con `FormData`, `forkJoin` y `switchMap`

El endpoint del backend `POST /api/files/product` acepta **un archivo por petición** (`multipart/form-data` con campo `'file'`) y responde con `{ fileName: string }` (además de `secureUrl`).

Para subir N imágenes a la vez y guardar el producto cuando todas hayan terminado:

1. **`uploadImage(imageFile)`:** empaqueta un `File` en `FormData` y proyecta únicamente `resp.fileName`.
2. **`uploadImages(images?: FileList)`:** convierte el `FileList` en un array de observables y los lanza **en paralelo** con **`forkJoin`**. Si no hay archivos seleccionados, devuelve `of([])`.
3. **`switchMap` en `updateProduct` y `createProduct`:** espera a `uploadImages(imageFileList)`, combina las imágenes antiguas con los nuevos `imageNames` y envía finalmente el `PATCH` o `POST` del producto.

=== "products.service.ts (subida + creación y actualización)"
    ```typescript title="src/app/products/services/products.service.ts" hl_lines="3 18-37 40-56 58-72"
    import { Service, inject } from '@angular/core';
    import { HttpClient } from '@angular/common/http';
    import { Observable, forkJoin, map, of, switchMap, tap } from 'rxjs';
    // ... resto de imports

    // ... dentro de @Service() export class ProductsService:

      updateProduct(
        id: string,
        productLike: Partial<Product>,
        imageFileList?: FileList,
      ): Observable<Product> {
        const currentImages = productLike.images ?? [];

        return this.uploadImages(imageFileList).pipe(
          map((imageNames) => ({
            ...productLike,
            images: [...currentImages, ...imageNames], // (1)!
          })),
          switchMap((updatedProduct) =>
            this.http.patch<Product>(`${baseUrl}/products/${id}`, updatedProduct),
          ),
          tap((product) => this.updateProductCache(product)),
        );
      }

      createProduct(
        productLike: Partial<Product>,
        imageFileList?: FileList,
      ): Observable<Product> {
        const currentImages = productLike.images ?? [];

        return this.uploadImages(imageFileList).pipe(
          map((imageNames) => ({
            ...productLike,
            images: [...currentImages, ...imageNames], // (2)!
          })),
          switchMap((newProduct) =>
            this.http.post<Product>(`${baseUrl}/products`, newProduct),
          ),
          tap((product) => {
            this.productsCache.clear();
            this.productCache.set(product.id, product);
          }),
        );
      }

      uploadImages(images?: FileList): Observable<string[]> {
        if (!images || images.length === 0) return of([]);

        const uploadObservables = Array.from(images).map((imageFile) =>
          this.uploadImage(imageFile),
        );

        return forkJoin(uploadObservables); // (3)!
      }

      uploadImage(imageFile: File): Observable<string> {
        const formData = new FormData();
        formData.append('file', imageFile);

        return this.http
          .post<{ fileName: string }>(`${baseUrl}/files/product`, formData)
          .pipe(map((resp) => resp.fileName));
      }
    ```

1. Preservamos las imágenes que ya tenía el producto en la base de datos y añadimos al final los nombres recién subidos.
2. **Mejora importante sobre el código del vídeo original:** aplicamos exactamente el mismo pipeline `uploadImages(imageFileList)` + `switchMap` dentro de `createProduct()`, de modo que al dar de alta un artículo nuevo desde cero ya pueda llevar sus fotografías asociadas desde el primer guardado.
3. **`forkJoin`** ejecuta todas las peticiones HTTP simultáneamente y emite un único array `string[]` cuando **todas** han completado con éxito.

---

## 5. Despliegue Full-Stack en Producción (Neon + Render + Netlify)

Una vez verificada la aplicación en local, publicamos cada capa en servicios gratuitos o de capa *starter* en la nube siguiendo exactamente el orden inverso de dependencias: **Base de Datos → Backend → Frontend**.

### 5.1. Base de datos PostgreSQL en **Neon.tech**

1. Crea una cuenta en [neon.tech](https://neon.tech/) y genera un proyecto nuevo (por ejemplo `teslo-shop-db`).
2. En el panel de conexión (*Connection Details*), anota los cinco parámetros individuales que necesita NestJS/TypeORM:
   * `DB_HOST` (ej. `ep-xxx.eu-central-1.aws.neon.tech`)
   * `DB_NAME` (ej. `neondb`)
   * `DB_USERNAME`
   * `DB_PASSWORD`
   * `DB_PORT` (`5432`)

### 5.2. Backend NestJS en **Render**

1. Sube o enlaza tu repositorio de NestJS (`complete-backend-paginated`) en [render.com](https://render.com/) como **New Web Service**.
2. Selecciona **Docker** o **Node** (`npm install && npm run build`, comando de arranque `npm run start:prod`).
3. Configura las **Environment Variables** en Render:
   * `STAGE=prod` *(activa la conexión SSL obligatoria para Neon PostgreSQL en TypeORM)*.
   * `JWT_SECRET=<tu-clave-secreta-larga-de-produccion>`
   * `HOST_API=https://tu-servicio-nest.onrender.com/api`
   * `DB_HOST`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, `DB_PORT=5432`
4. Una vez desplegado, abre `https://tu-servicio-nest.onrender.com/api/seed` una sola vez para poblar la base de datos de producción.

!!! note "Arranque en frío y CORS en producción"
    En el plan gratuito de Render el servidor entra en reposo tras 15 minutos de inactividad (la primera petición puede tardar ~30-50 segundos). Además, verifica que el backend tenga CORS habilitado para el dominio de tu frontend en Netlify y recuerda que el disco efímero de Render borra archivos subidos localmente cuando el contenedor se reinicia (para persistencia real de imágenes en producción se recomienda S3, Cloudinary o Supabase Storage).

### 5.3. Frontend Angular en **Netlify** y solución al `404` en SPAs

1. Actualiza `src/environments/environment.ts` apuntando a tu API real en Render:
   ```typescript title="src/environments/environment.ts"
   export const environment = {
     baseUrl: 'https://tu-servicio-nest.onrender.com/api',
   };
   ```
2. Genera el paquete optimizado de producción:
   ```bash
   ng build
   ```
   El resultado compilado se genera dentro de `dist/teslo-shop/browser`.
3. **Problema clásico al recargar subrutas en Netlify:** si entras directamente o pulsas ++f5++ en `https://tu-tienda.netlify.app/admin/products`, el servidor web de Netlify busca una carpeta física llamada `/admin/products/index.html` y devuelve **404 Not Found**. Disponemos de **dos soluciones**:

=== "Opción A: withHashLocation() (Enfoque del curso)"
    Añadimos `withHashLocation()` en `src/app/app.config.ts`. Las rutas pasan a usar almohadilla (`/#/admin/products`), de forma que el servidor siempre sirve `index.html` y Angular resuelve todo en el cliente sin configurar nada en el hosting:

    ```typescript title="src/app/app.config.ts" hl_lines="2 10"
    import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
    import { provideRouter, withHashLocation } from '@angular/router';
    import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';

    import { authInterceptor } from '@auth/interceptors/auth.interceptor';
    import { routes } from './app.routes';

    export const appConfig: ApplicationConfig = {
      providers: [
        provideBrowserGlobalErrorListeners(),
        provideRouter(routes, withHashLocation()),
        provideHttpClient(withFetch(), withInterceptors([authInterceptor])),
      ],
    };
    ```

=== "Opción B: Archivo _redirects (URLs limpias en Netlify)"
    Si prefieres mantener URLs sin `#` (`/admin/products`), crea el archivo `public/_redirects` para indicar a Netlify que redirija cualquier ruta al `index.html` de Angular:

    ```text title="public/_redirects"
    /* /index.html 200
    ```

4. Sube la carpeta `dist/teslo-shop/browser` a Netlify (*Manual Deploy* o conectando tu repositorio GitHub con comando `npm run build` y directorio de publicación `dist/teslo-shop/browser`).

---

## 🧩 Tareas Prácticas y Checklist Final

### Tarea 1: Botón rápido para quitar una imagen pendiente antes de guardar
Añade un botón de cierre (`×`) sobre cada miniatura temporal de `tempImages()` para que el administrador pueda descartar las vistas previas antes de enviar el formulario.

??? success "Ver solución propuesta"
    ```typescript
    // Método auxiliar en product-details.ts
    clearTempImages() {
      this.revokeTempImages();
      this.tempImages.set([]);
      this.imageFileList = undefined;
    }
    ```
    ```html
    <!-- En product-details.html, encima de la cuadrícula de miniaturas -->
    @if (tempImages().length > 0) {
      <div class="flex justify-between items-center mt-2">
        <span class="text-xs text-base-content/70">Imágenes listas para subir ({{ tempImages().length }})</span>
        <button type="button" class="btn btn-xs btn-ghost text-error" (click)="clearTempImages()">
          Descartar selección
        </button>
      </div>
    }
    ```

### Checklist de puesta en producción

- [ ] `src/environments/environment.ts` apunta a la URL HTTPS de Render (no a `localhost:3000`).
- [ ] `ng build` finaliza sin errores de compilación ni rutas rotas.
- [ ] Base de datos en **Neon.tech** sembrada mediante `/api/seed` y credenciales configuradas en **Render** con `STAGE=prod`.
- [ ] Configurado `withHashLocation()` (o `public/_redirects`) para evitar errores `404` al recargar rutas hijas en **Netlify**.
- [ ] Probado el ciclo completo en producción: catálogo paginado, inicio de sesión, acceso al panel admin, edición de producto y subida de imágenes.

---

## 📝 Autoevaluación rápida

??? question "1. ¿Por qué `ProductImagePipe` comprueba `value.startsWith('blob:')` antes de concatenar `${baseUrl}/files/product/`?"
    Porque cuando el usuario selecciona archivos locales con `URL.createObjectURL(file)`, el navegador genera una URL temporal en memoria con esquema `blob:`. Si el Pipe le antepusiera la URL del backend, la imagen se rompería al intentar pedir una ruta HTTP inexistente.

??? question "2. ¿Qué papel desempeñan `forkJoin` y `switchMap` juntos al subir imágenes?"
    `forkJoin` dispara en paralelo todas las peticiones `POST /files/product` (una por cada imagen) y espera a que todas devuelvan su `fileName`. A continuación, `switchMap` recibe ese array completo de nombres, los fusiona con el producto y ejecuta de forma encadenada el `PATCH` o `POST` final.

??? question "3. ¿Qué problema resuelve `withHashLocation()` al desplegar una SPA Angular en hosting estático como Netlify?"
    Evita que al recargar o abrir directamente una ruta hija (como `/admin/products`) el servidor estático devuelva `404 Not Found` al no encontrar un archivo físico con esa ruta; todo lo que sigue a `#/` se resuelve íntegramente en el navegador tras servir `/index.html`.
