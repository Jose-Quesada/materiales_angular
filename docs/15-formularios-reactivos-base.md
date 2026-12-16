---
icon: lucide/clipboard-list
title: 15. FormulariosApp - Reactivos y Dinámicos
---

# Sección 15: FormulariosApp — Formularios Reactivos con PrimeNG (Tema Aura)

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-pro">PrimeNG · Tema Aura</span>
  <span class="badge badge-standalone">ReactiveFormsModule</span>
  <span class="badge badge-signals">FormBuilder &amp; FormArray</span>
</div>

En la mayoría de aplicaciones reales necesitamos **recoger información del usuario, validarla en tiempo real, mostrar errores claros y permitir añadir o eliminar campos dinámicamente**. En lugar de conformarnos con formularios HTML planos, en esta unidad construimos **FormulariosApp** (`06-reactive-forms-app`) integrando desde cero **PrimeNG** (con su sistema de diseño **Aura** y **PrimeIcons**) sobre **Formularios Reactivos de Angular**.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `06-reactive-forms-app` (Formularios reactivos, dinámicos, validaciones y selectores anidados con interfaz empresarial).
* **Stack Tecnológico (Angular 22):** `ReactiveFormsModule`, `FormGroup`, `FormControl`, `FormArray`, `FormBuilder`, `Validators`, carga perezosa con `loadChildren`, **PrimeNG** (`@primeuix/themes/aura`, `primeicons`), `JsonPipe`.
* **Patrones Arquitectónicos:**
  * **Reactive Forms (Model-Driven):** la estructura, validaciones y estado viven en TypeScript; los componentes de PrimeNG se conectan directamente mediante `formControlName`, `[formControl]` y `[invalid]`.
  * **Utility Validation Layer (`FormUtils`):** centralización de lectura de errores para no duplicar lógica entre pantallas.
* **Código Fuente Base de Referencia:** [GitHub - DevTalles FormulariosApp (fin-seccion-14)](https://github.com/DevTalles-corp/angular-reactive-forms/tree/fin-seccion-14) *(mejorado en esta guía con **PrimeNG Aura** y sintaxis Angular 22 sin sufijo `.component`)*.

![Wireframe visual de FormulariosApp con PrimeNG tema Aura, p-menu, p-card, p-toast y p-tag](assets/images/formularios-app-layout-wireframe.svg)

!!! info "📖 Referencias Oficiales de Consulta"
    * **Manual de Referencia del Curso:** [12. Formularios en Angular (Reactive Forms)](manual/12-formularios.md#seccion-2-reactive-forms-enfoque-principal)
    * **Documentación Oficial de PrimeNG:** [Instalación en Angular](https://primeng.org/installation) · [Sistema de Temas (Aura)](https://primeng.org/theming/styled) · [PrimeIcons](https://primeng.org/icons)

---

## 1. Inicio del Proyecto, Instalación de PrimeNG desde Cero y Rutas

### 1.1. Creación del proyecto e instalación de PrimeNG

Creamos una aplicación nueva en Angular 22 con CSS estándar (sin SSR/SSG):

```bash
ng new reactive-forms-app
# Elegimos CSS y respondemos No (N) a SSR/SSG
mv reactive-forms-app 06-reactive-forms-app
cd 06-reactive-forms-app
```

A continuación instalamos **tres paquetes oficiales** de PrimeNG:
1. **`primeng`:** los componentes de interfaz (`p-menu`, `p-card`, `p-inputnumber`, `p-password`, `p-select`, `p-toast`...).
2. **`@primeuix/themes`:** los presets visuales modernos (**Aura**, Lara, Material y Nora) basados en variables CSS nativas.
3. **`primeicons`:** librería oficial de iconos vectoriales (`pi pi-save`, `pi-trash`, `pi-spinner`...).

```bash
npm install primeng @primeuix/themes primeicons
```

### 1.2. Configurar `app.config.ts` y `styles.css`

Registramos las animaciones asíncronas de Angular y el proveedor **`providePrimeNG`** en `src/app/app.config.ts` activando el preset **Aura**, el efecto de onda al hacer clic (`ripple: true`) y un selector de modo oscuro (`.app-dark`) para poder alternar entre tema claro y oscuro con un botón:

=== "src/app/app.config.ts"
    ```typescript title="src/app/app.config.ts" hl_lines="3-5 9-19"
    import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
    import { provideRouter } from '@angular/router';
    import { provideAnimationsAsync } from '@angular/platform-browser/animations/async'; // (1)!
    import { providePrimeNG } from 'primeng/config';
    import Aura from '@primeuix/themes/aura';

    import { routes } from './app.routes';

    export const appConfig: ApplicationConfig = {
      providers: [
        provideBrowserGlobalErrorListeners(),
        provideRouter(routes),
        provideAnimationsAsync(),
        providePrimeNG({
          ripple: true,
          theme: {
            preset: Aura, // (2)!
            options: {
              darkModeSelector: '.app-dark', // (3)!
            },
          },
        }),
      ],
    };
    ```

    1. Requerido por componentes de PrimeNG con transiciones y desplegables (`Select`, `Toast`, `Password`).
    2. Carga la paleta, tipografía y radios de borde del tema oficial **Aura**. Puedes cambiar `Aura` por `Lara` o `Nora` en una sola línea.
    3. Al añadir o quitar la clase `app-dark` en `<html>`, toda la aplicación cambia automáticamente al modo oscuro.

=== "src/styles.css"
    ```css title="src/styles.css" hl_lines="2"
    /* Iconos oficiales de PrimeNG */
    @import "primeicons/primeicons.css";

    :root {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    }

    body {
      margin: 0;
      background-color: var(--p-surface-ground);
      color: var(--p-text-color);
    }

    /* Shell de dos columnas para FormulariosApp */
    .app-topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0.9rem 1.5rem;
      background-color: var(--p-surface-card);
      border-bottom: 1px solid var(--p-surface-border);
    }

    .app-shell {
      max-width: 1180px;
      margin: 1.5rem auto;
      padding: 0 1rem;
      display: grid;
      grid-template-columns: 260px 1fr;
      gap: 1.5rem;
      align-items: start;
    }

    @media (max-width: 768px) {
      .app-shell {
        grid-template-columns: 1fr;
      }
    }

    /* Clases utilitarias para formularios limpios */
    .form-stack {
      display: flex;
      flex-direction: column;
      gap: 1.25rem;
    }

    .field-block {
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .form-actions {
      display: flex;
      justify-content: flex-end;
      margin-top: 0.5rem;
    }

    .debug-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1rem;
      margin-top: 1.5rem;
    }

    .debug-tags {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1rem;
    }

    pre {
      margin: 0.35rem 0 0 0;
      padding: 0.75rem;
      border-radius: 8px;
      background-color: var(--p-content-hover-background);
      font-size: 0.85rem;
      overflow-x: auto;
    }
    ```

!!! tip "🎨 Ventaja de usar variables semánticas (`var(--p-surface-card)`)"
    Observa que en `styles.css` no hemos escrito ningún color fijo (ni `#ffffff` ni `#111827`). Al usar las **variables de diseño de PrimeNG**, nuestro layout se adapta automáticamente si activas el **Modo Oscuro**.

### 1.3. Mapa de componentes PrimeNG que usaremos en esta guía

| Componente | Módulo de importación | Para qué lo usamos | Documentación oficial |
| :--- | :--- | :--- | :--- |
| **`<p-menu>`** | `MenuModule` (`primeng/menu`) | Menú lateral agrupado con iconos y `routerLink` | [PrimeNG Menu](https://primeng.org/menu) |
| **`<p-card>`** | `CardModule` (`primeng/card`) | Tarjetas elevadas para formulario y panel de depuración | [PrimeNG Card](https://primeng.org/card) |
| **`pInputText`** | `InputTextModule` (`primeng/inputtext`) | Campos de texto estilizados con soporte `[invalid]` | [PrimeNG InputText](https://primeng.org/inputtext) |
| **`<p-floatlabel>`** | `FloatLabelModule` (`primeng/floatlabel`) | Etiqueta flotante animada sobre el campo | [PrimeNG FloatLabel](https://primeng.org/floatlabel) |
| **`<p-inputnumber>`** | `InputNumberModule` (`primeng/inputnumber`) | Números formateados (moneda EUR, botones `+/-`) | [PrimeNG InputNumber](https://primeng.org/inputnumber) |
| **`<p-inputgroup>`** | `InputGroupModule` (`primeng/inputgroup`) | Input + botón unidos en línea para `FormArray` | [PrimeNG InputGroup](https://primeng.org/inputgroup) |
| **`<p-message>`** | `MessageModule` (`primeng/message`) | Mensajes de error limpios con icono | [PrimeNG Message](https://primeng.org/message) |
| **`<p-button>`** | `ButtonModule` (`primeng/button`) | Botones con icono, severidad y spinner de carga | [PrimeNG Button](https://primeng.org/button) |
| **`<p-toast>`** | `ToastModule` (`primeng/toast`) | Avisos flotantes al guardar con `MessageService` | [PrimeNG Toast](https://primeng.org/toast) |
| **`<p-tag>`** | `TagModule` (`primeng/tag`) | Insignias visuales de estado (`VALID`, `DIRTY`, `TOUCHED`) | [PrimeNG Tag](https://primeng.org/tag) |

### 1.4. Estructura de carpetas, páginas y rutas perezosas (`loadChildren`)

Organizamos `src/app/` separando tres áreas funcionales (`reactive/`, `auth/` y `country/`), componentes compartidos (`shared/`) y utilidades (`utils/`):

```text
src/app/
├── auth/
│   ├── auth.routes.ts
│   └── pages/register-page/
├── country/
│   ├── country.routes.ts
│   └── pages/country-page/
├── reactive/
│   ├── reactive.routes.ts
│   └── pages/
│       ├── basic-page/
│       ├── dynamic-page/
│       └── switches-page/
├── shared/
│   └── components/side-menu/
└── utils/
    └── form-utils.ts
```

Generamos las páginas y el menú lateral con Angular CLI:

```bash
ng g c reactive/pages/basic-page --skip-tests --inline-style
ng g c reactive/pages/dynamic-page --skip-tests --inline-style
ng g c reactive/pages/switches-page --skip-tests --inline-style
ng g c auth/pages/register-page --skip-tests --inline-style
ng g c country/pages/country-page --skip-tests --inline-style
ng g c shared/components/side-menu --skip-tests --inline-style
```

Definimos el enrutamiento modular con **carga perezosa (*Lazy Loading*)**:

=== "app.routes.ts"
    ```typescript title="src/app/app.routes.ts" hl_lines="6 10 14"
    import { Routes } from '@angular/router';

    export const routes: Routes = [
      {
        path: 'reactive',
        loadChildren: () =>
          import('./reactive/reactive.routes').then((m) => m.reactiveRoutes), // (1)!
      },
      {
        path: 'auth',
        loadChildren: () => import('./auth/auth.routes'), // (2)!
      },
      {
        path: 'country',
        loadChildren: () =>
          import('./country/country.routes').then((m) => m.countryRoutes),
      },
      {
        path: '**',
        redirectTo: 'reactive',
      },
    ];
    ```

    1. Con exportación nombrada (`export const reactiveRoutes`), extraemos la propiedad mediante `.then((m) => m.reactiveRoutes)`.
    2. Con `export default authRoutes;` al final de `auth.routes.ts`, Angular importa directamente el array.

=== "reactive.routes.ts"
    ```typescript title="src/app/reactive/reactive.routes.ts"
    import { Routes } from '@angular/router';
    import { BasicPage } from './pages/basic-page/basic-page';
    import { DynamicPage } from './pages/dynamic-page/dynamic-page';
    import { SwitchesPage } from './pages/switches-page/switches-page';

    export const reactiveRoutes: Routes = [
      {
        path: '',
        children: [
          {
            path: 'basic',
            title: 'Básicos',
            component: BasicPage,
          },
          {
            path: 'dynamic',
            title: 'Dinámicos',
            component: DynamicPage,
          },
          {
            path: 'switches',
            title: 'Switches',
            component: SwitchesPage,
          },
          {
            path: '**',
            redirectTo: 'basic',
          },
        ],
      },
    ];
    ```

=== "auth.routes.ts y country.routes.ts"
    ```typescript title="src/app/auth/auth.routes.ts"
    import { Routes } from '@angular/router';
    import { RegisterPage } from './pages/register-page/register-page';

    export const authRoutes: Routes = [
      {
        path: '',
        children: [
          {
            path: 'sign-up',
            component: RegisterPage,
          },
          {
            path: '**',
            redirectTo: 'sign-up',
          },
        ],
      },
    ];

    export default authRoutes;
    ```

    ```typescript title="src/app/country/country.routes.ts"
    import { Routes } from '@angular/router';
    import { CountryPage } from './pages/country-page/country-page';

    export const countryRoutes: Routes = [
      {
        path: '',
        component: CountryPage,
      },
    ];
    ```

### 1.5. Menú lateral profesional `SideMenu` con `<p-menu>` y contenedor principal `App`

En `SideMenu`, en lugar de construir listas HTML a mano, usamos **`<p-menu>`** alimentado por un array tipado **`MenuItem[]`** de `'primeng/api'`, derivando las rutas hijas de `reactiveRoutes` con sus iconos `PrimeIcons`:

=== "side-menu.ts"
    ```typescript title="src/app/shared/components/side-menu/side-menu.ts" hl_lines="2-3 15-22"
    import { Component } from '@angular/core';
    import { MenuItem } from 'primeng/api';
    import { MenuModule } from 'primeng/menu';
    import { reactiveRoutes } from '../../../reactive/reactive.routes';

    const reactiveItems = reactiveRoutes[0].children ?? [];

    const iconByPath: Record<string, string> = {
      basic: 'pi pi-sliders-h',
      dynamic: 'pi pi-list',
      switches: 'pi pi-check-square',
    };

    @Component({
      selector: 'app-side-menu',
      imports: [MenuModule],
      templateUrl: './side-menu.html',
    })
    export class SideMenu {
      menuItems: MenuItem[] = [
        {
          label: 'Reactive',
          items: reactiveItems
            .filter((item) => item.path !== '**')
            .map((item) => ({
              label: `${item.title}`,
              icon: iconByPath[item.path ?? ''] ?? 'pi pi-circle',
              routerLink: `/reactive/${item.path}`,
            })),
        },
        {
          label: 'Auth',
          items: [
            {
              label: 'Registro',
              icon: 'pi pi-user-plus',
              routerLink: '/auth/sign-up',
            },
          ],
        },
        {
          label: 'Países',
          items: [
            {
              label: 'Selectores v5',
              icon: 'pi pi-globe',
              routerLink: '/country',
            },
          ],
        },
      ];
    }
    ```

=== "side-menu.html"
    ```html title="src/app/shared/components/side-menu/side-menu.html"
    <p-menu [model]="menuItems" [style]="{ width: '100%' }" />
    ```

=== "app.ts y app.html"
    ```typescript title="src/app/app.ts" hl_lines="3-5 12 18-23"
    import { Component, signal } from '@angular/core';
    import { RouterOutlet } from '@angular/router';
    import { MessageService } from 'primeng/api';
    import { ButtonModule } from 'primeng/button';
    import { ToastModule } from 'primeng/toast';
    import { SideMenu } from './shared/components/side-menu/side-menu';

    @Component({
      selector: 'app-root',
      imports: [RouterOutlet, SideMenu, ToastModule, ButtonModule],
      providers: [MessageService], // (1)!
      templateUrl: './app.html',
    })
    export class App {
      isDark = signal(false);

      toggleDarkMode(): void {
        this.isDark.update((v) => !v);
        document.documentElement.classList.toggle('app-dark', this.isDark());
      }
    }
    ```

    1. Proveemos `MessageService` en el componente raíz para que cualquier página pueda lanzar notificaciones flotantes en `<p-toast />`.

    ```html title="src/app/app.html"
    <p-toast />

    <header class="app-topbar">
      <div style="display: flex; align-items: center; gap: 0.6rem; font-weight: 700;">
        <i class="pi pi-box" style="color: var(--p-primary-color); font-size: 1.25rem;"></i>
        <span>FormulariosApp · PrimeNG Aura</span>
      </div>

      <p-button
        [icon]="isDark() ? 'pi pi-sun' : 'pi pi-moon'"
        [label]="isDark() ? 'Tema claro' : 'Tema oscuro'"
        severity="secondary"
        [outlined]="true"
        size="small"
        (onClick)="toggleDarkMode()"
      />
    </header>

    <div class="app-shell">
      <aside>
        <app-side-menu />
      </aside>

      <main>
        <router-outlet />
      </main>
    </div>
    ```

---

## 2. ¿Qué son los Formularios Reactivos? `FormGroup`, `FormControl` y `FormBuilder`

Si vienes de trabajar con HTML clásico o incluso con `[(ngModel)]`, al principio te preguntarás: *«¿Por qué necesito declarar controles en TypeScript si PrimeNG ya dibuja los inputs?»*.

Con **Reactive Forms (`ReactiveFormsModule`)**, ==el formulario es un árbol de objetos en TypeScript que Angular mantiene sincronizado con cada componente PrimeNG==:

* **`FormControl`:** representa un único campo (por ejemplo, el nombre de un producto o su precio). Guarda su valor actual, si ha sido modificado, si ha perdido el foco y sus errores.
* **`FormGroup`:** agrupa varios `FormControl` bajo un objeto con nombre (`{ name, price, inStorage }`). El grupo es válido solo cuando **todos** sus hijos lo son.
* **`FormArray`:** agrupa una lista dinámica de controles por índice numérico.

![Jerarquía de controles reactivos y ciclo de estados de validación en Angular](assets/images/formularios-arbol-controles.svg)

### 2.1. Los 4 pares de estado de cualquier control

| Propiedad | Opuesta | Significado práctico |
| :--- | :--- | :--- |
| **`valid`** | `invalid` | `true` si cumple todas sus validaciones; `false` si tiene al menos un fallo en `errors`. |
| **`pristine`** | `dirty` | `pristine` significa «intacto desde que se cargó o restableció»; pasa a `dirty` al escribir. |
| **`untouched`** | `touched` | `touched` pasa a `true` al perder el foco (`blur`) o al ejecutar `markAllAsTouched()`. |
| **`pending`** | — | `true` mientras espera una validación asíncrona contra el servidor. |

!!! tip "📌 Cómo conecta PrimeNG con la validación (`[invalid]` + `<p-message>`)"
    Todos los componentes de formulario de PrimeNG aceptan la propiedad booleana **`[invalid]="..."`**. Cuando es `true`, PrimeNG pinta automáticamente el borde del input y su etiqueta flotante en color rojo siguiendo el tema Aura. Combinándolo con **`errors && touched`** evitamos mostrar errores en rojo nada más abrir la página.

### 2.2. Creando `BasicPage`: `FormBuilder` frente a `new FormGroup`

=== "Con FormBuilder (Recomendado)"
    ```typescript title="src/app/reactive/pages/basic-page/basic-page.ts" hl_lines="15 17-21"
    import { JsonPipe } from '@angular/common';
    import { Component, inject } from '@angular/core';
    import {
      FormBuilder,
      FormGroup,
      ReactiveFormsModule,
      Validators,
    } from '@angular/forms';

    @Component({
      selector: 'app-basic-page',
      imports: [JsonPipe, ReactiveFormsModule], // (1)!
      templateUrl: './basic-page.html',
    })
    export class BasicPage {
      private fb = inject(FormBuilder); // (2)!

      myForm: FormGroup = this.fb.group({
        name: ['', [Validators.required, Validators.minLength(3)]], // (3)!
        price: [0, [Validators.required, Validators.min(10)]],
        inStorage: [0, [Validators.required, Validators.min(0)]],
      });
    }
    ```

    1. **Obligatorio:** sin `ReactiveFormsModule` en `imports`, Angular no reconocerá `[formGroup]` ni `formControlName`.
    2. `FormBuilder` simplifica la creación de grupos y arrays sin escribir `new FormControl(...)` en cada campo.
    3. Formato de tupla: `[valorInicial, validadoresSíncronos, validadoresAsíncronos]`.

=== "Equivalente manual con new FormGroup"
    ```typescript
    import { FormControl, FormGroup, Validators } from '@angular/forms';

    myForm = new FormGroup({
      name: new FormControl('', [Validators.required, Validators.minLength(3)]),
      price: new FormControl(0, [Validators.required, Validators.min(10)]),
      inStorage: new FormControl(0, [Validators.required, Validators.min(0)]),
    });
    ```

!!! info "📖 Profundiza en el Manual de Referencia"
    Tienes todos los métodos (`setValue`, `patchValue`, `reset`, `getRawValue`) en **[Manual 12: `FormControl`, `FormGroup` y `FormBuilder`](manual/12-formularios.md#formcontrol)**.

---

## 3. Validaciones Integradas, Componentes PrimeNG y Notificación Toast

En `BasicPage` combinamos:
* **`<p-card>`** como contenedor elevado.
* **`<p-floatlabel variant="on">` + `pInputText`** para el nombre del producto.
* **`<p-inputnumber>`** con formato euro (`mode="currency" currency="EUR" locale="es-ES"`) para el precio, y botones incremento/decremento (`[showButtons]="true"`) para las existencias.
* **`<p-message severity="error" size="small" variant="simple">`** para los errores de validación.
* **`MessageService`** (inyectado desde `App`) para lanzar un aviso verde con `<p-toast />` cuando el producto se guarda correctamente.
* **`<p-tag>`** en el panel inferior de depuración para ver al instante `VALID`, `PRISTINE` y `TOUCHED`.

=== "basic-page.ts (Fase 1 con métodos locales)"
    ```typescript title="src/app/reactive/pages/basic-page/basic-page.ts" hl_lines="15-24 41 68-86"
    import { JsonPipe } from '@angular/common';
    import { Component, inject } from '@angular/core';
    import {
      FormBuilder,
      FormGroup,
      ReactiveFormsModule,
      Validators,
    } from '@angular/forms';
    import { MessageService } from 'primeng/api';
    import { ButtonModule } from 'primeng/button';
    import { CardModule } from 'primeng/card';
    import { FloatLabelModule } from 'primeng/floatlabel';
    import { InputNumberModule } from 'primeng/inputnumber';
    import { InputTextModule } from 'primeng/inputtext';
    import { MessageModule } from 'primeng/message';
    import { TagModule } from 'primeng/tag';

    @Component({
      selector: 'app-basic-page',
      imports: [
        JsonPipe,
        ReactiveFormsModule,
        CardModule,
        FloatLabelModule,
        InputTextModule,
        InputNumberModule,
        MessageModule,
        ButtonModule,
        TagModule,
      ],
      templateUrl: './basic-page.html',
    })
    export class BasicPage {
      private fb = inject(FormBuilder);
      private messageService = inject(MessageService);

      myForm: FormGroup = this.fb.group({
        name: ['', [Validators.required, Validators.minLength(3)]],
        price: [0, [Validators.required, Validators.min(10)]],
        inStorage: [0, [Validators.required, Validators.min(0)]],
      });

      isValidField(fieldName: string): boolean {
        const control = this.myForm.controls[fieldName];
        return !!control?.errors && control.touched;
      }

      getFieldError(fieldName: string): string | null {
        const control = this.myForm.controls[fieldName];
        if (!control) return null;

        const errors = control.errors ?? {};

        for (const key of Object.keys(errors)) {
          switch (key) {
            case 'required':
              return 'Este campo es obligatorio';
            case 'minlength':
              return `Mínimo de ${errors['minlength'].requiredLength} caracteres.`;
            case 'min':
              return `Valor mínimo de ${errors['min'].min}`;
          }
        }

        return null;
      }

      onSave(): void {
        if (this.myForm.invalid) {
          this.myForm.markAllAsTouched(); // (1)!
          return;
        }

        this.messageService.add({
          severity: 'success',
          summary: 'Producto guardado',
          detail: `${this.myForm.value.name} registrado correctamente`,
        });

        this.myForm.reset({ // (2)!
          price: 0,
          inStorage: 0,
        });
      }
    }
    ```

    1. Revela de golpe todos los bordes rojos `[invalid]` y mensajes `<p-message>` si el usuario pulsa **Guardar** sin rellenar los campos.
    2. Reinicia `name` a vacío y fija `price` e `inStorage` en `0` para evitar valores `null` en los `p-inputnumber`.

=== "basic-page.html (con PrimeNG Aura)"
    ```html title="src/app/reactive/pages/basic-page/basic-page.html" hl_lines="6-18 24-31 44-50 61-65"
    <p-card header="Reactivos: Básicos" subheader="Control de producto con validación reactiva">
      <form autocomplete="off" [formGroup]="myForm" (ngSubmit)="onSave()" class="form-stack">
        <!-- Campo de producto con FloatLabel -->
        <div class="field-block">
          <p-floatlabel variant="on">
            <input
              pInputText
              id="name"
              formControlName="name"
              [fluid]="true"
              [invalid]="isValidField('name')"
            />
            <label for="name">Nombre del producto</label>
          </p-floatlabel>

          @if (isValidField('name')) {
            <p-message severity="error" size="small" variant="simple">
              {{ getFieldError('name') }}
            </p-message>
          }
        </div>

        <!-- Campo de precio en Euros -->
        <div class="field-block">
          <label for="price" style="font-weight: 600;">Precio (€)</label>
          <p-inputnumber
            inputId="price"
            formControlName="price"
            mode="currency"
            currency="EUR"
            locale="es-ES"
            [fluid]="true"
            [invalid]="isValidField('price')"
          />

          @if (isValidField('price')) {
            <p-message severity="error" size="small" variant="simple">
              {{ getFieldError('price') }}
            </p-message>
          }
        </div>

        <!-- Campo de existencias con botones +/- -->
        <div class="field-block">
          <label for="inStorage" style="font-weight: 600;">Existencias</label>
          <p-inputnumber
            inputId="inStorage"
            formControlName="inStorage"
            [showButtons]="true"
            [min]="0"
            [fluid]="true"
            [invalid]="isValidField('inStorage')"
          />

          @if (isValidField('inStorage')) {
            <p-message severity="error" size="small" variant="simple">
              {{ getFieldError('inStorage') }}
            </p-message>
          }
        </div>

        <div class="form-actions">
          <p-button type="submit" label="Guardar" icon="pi pi-save" />
        </div>
      </form>
    </p-card>

    <!-- Panel didáctico de depuración con p-tag -->
    <div style="margin-top: 1.5rem;">
      <p-card header="Estado Reactivo en Vivo">
        <div class="debug-tags">
          <p-tag
            [value]="'VALID: ' + myForm.valid"
            [severity]="myForm.valid ? 'success' : 'danger'"
          />
          <p-tag
            [value]="'PRISTINE: ' + myForm.pristine"
            [severity]="myForm.pristine ? 'info' : 'warn'"
          />
          <p-tag
            [value]="'TOUCHED: ' + myForm.touched"
            [severity]="myForm.touched ? 'info' : 'secondary'"
          />
        </div>

        <div class="debug-grid">
          <div>
            <strong>Value</strong>
            <pre>{{ myForm.value | json }}</pre>
          </div>
          <div>
            <strong>Errores en name</strong>
            <pre>{{ myForm.controls['name'].errors | json }}</pre>
          </div>
          <div>
            <strong>Errores en price</strong>
            <pre>{{ myForm.controls['price'].errors | json }}</pre>
          </div>
        </div>
      </p-card>
    </div>
    ```

---

## 4. Reutilización Profesional con la Clase `FormUtils`

Copiar `isValidField` y `getFieldError` en cada componente rompería el principio *DRY*. Centralizamos esa lógica en **`FormUtils`** (`src/app/utils/form-utils.ts`):

```typescript title="src/app/utils/form-utils.ts"
import { FormArray, FormGroup, ValidationErrors } from '@angular/forms';

export class FormUtils {
  static getTextError(errors: ValidationErrors): string | null {
    for (const key of Object.keys(errors)) {
      switch (key) {
        case 'required':
          return 'Este campo es obligatorio';

        case 'minlength':
          return `Mínimo de ${errors['minlength'].requiredLength} caracteres.`;

        case 'min':
          return `Valor mínimo de ${errors['min'].min}`;
      }
    }

    return null;
  }

  static isValidField(form: FormGroup, fieldName: string): boolean {
    const control = form.controls[fieldName];
    return !!control?.errors && control.touched;
  }

  static getFieldError(form: FormGroup, fieldName: string): string | null {
    if (!form.controls[fieldName]) return null;

    const errors = form.controls[fieldName].errors ?? {};
    return FormUtils.getTextError(errors);
  }

  static isValidFieldInArray(formArray: FormArray, index: number): boolean {
    const control = formArray.controls[index];
    return !!control?.errors && control.touched;
  }

  static getFieldErrorInArray(
    formArray: FormArray,
    index: number
  ): string | null {
    if (formArray.controls.length === 0) return null;

    const errors = formArray.controls[index].errors ?? {};
    return FormUtils.getTextError(errors);
  }
}
```

*(Nota práctica: devolver siempre `boolean` en `isValidField` en lugar de `boolean | null` encaja directamente con el tipo `[invalid]="..."` de PrimeNG).*

---

### 📝 Tarea Práctica 1: Refactorizar `BasicPage` con `FormUtils` y añadir `Validators.max`

1. Elimina `isValidField` y `getFieldError` de `BasicPage`, expón `formUtils = FormUtils;` y actualiza `basic-page.html` para usar `formUtils.isValidField(myForm, '...')` y `formUtils.getFieldError(myForm, '...')`.
2. Añade a `price` la validación `Validators.max(10000)` y haz que `FormUtils.getTextError()` devuelva `"Valor máximo permitido: 10000"` leyendo `errors['max'].max`.

??? success "Solución Tarea 1 (desplegar para comprobar)"
    ```typescript title="src/app/utils/form-utils.ts (añadir case 'max')" hl_lines="4-5"
        case 'min':
          return `Valor mínimo de ${errors['min'].min}`;

        case 'max':
          return `Valor máximo permitido: ${errors['max'].max}`;
    ```

    ```typescript title="src/app/reactive/pages/basic-page/basic-page.ts (refactorizado)" hl_lines="6 10"
    import { FormUtils } from '../../../utils/form-utils';

    // Dentro de BasicPage:
      private fb = inject(FormBuilder);
      private messageService = inject(MessageService);
      formUtils = FormUtils;

      myForm: FormGroup = this.fb.group({
        name: ['', [Validators.required, Validators.minLength(3)]],
        price: [0, [Validators.required, Validators.min(10), Validators.max(10000)]],
        inStorage: [0, [Validators.required, Validators.min(0)]],
      });
    ```

    ```html title="basic-page.html (en price)"
    <p-inputnumber
      inputId="price"
      formControlName="price"
      mode="currency"
      currency="EUR"
      locale="es-ES"
      [fluid]="true"
      [invalid]="formUtils.isValidField(myForm, 'price')"
    />
    @if (formUtils.isValidField(myForm, 'price')) {
      <p-message severity="error" size="small" variant="simple">
        {{ formUtils.getFieldError(myForm, 'price') }}
      </p-message>
    }
    ```

---

## 5. Formularios Dinámicos con `FormArray` y `p-inputgroup` (`DynamicPage`)

Para listas de longitud variable (videojuegos favoritos, teléfonos o líneas de pedido) utilizamos **`FormArray`** combinado visualmente con **`<p-inputgroup>`** y botones con iconos `pi-plus` / `pi-trash`.

1. **Definición:** `favoriteGames: this.fb.array([ ... ], Validators.minLength(2))`.
2. **Getter:** `get favoriteGames(): FormArray { return this.myForm.get('favoriteGames') as FormArray; }`.
3. **Control suelto:** `newFavorite = new FormControl('', Validators.required)` conectado con `[formControl]="newFavorite"`, evitando el envío accidental del formulario al pulsar ++enter++ mediante `$event.preventDefault()`.

=== "dynamic-page.ts"
    ```typescript title="src/app/reactive/pages/dynamic-page/dynamic-page.ts" hl_lines="29-36 38 40-42 47 52"
    import { JsonPipe } from '@angular/common';
    import { Component, inject } from '@angular/core';
    import {
      FormArray,
      FormBuilder,
      FormControl,
      FormGroup,
      ReactiveFormsModule,
      Validators,
    } from '@angular/forms';
    import { ButtonModule } from 'primeng/button';
    import { CardModule } from 'primeng/card';
    import { InputGroupModule } from 'primeng/inputgroup';
    import { InputTextModule } from 'primeng/inputtext';
    import { MessageModule } from 'primeng/message';
    import { FormUtils } from '../../../utils/form-utils';

    @Component({
      selector: 'app-dynamic-page',
      imports: [
        JsonPipe,
        ReactiveFormsModule,
        CardModule,
        InputGroupModule,
        InputTextModule,
        ButtonModule,
        MessageModule,
      ],
      templateUrl: './dynamic-page.html',
    })
    export class DynamicPage {
      private fb = inject(FormBuilder);
      formUtils = FormUtils;

      myForm: FormGroup = this.fb.group({
        name: ['', [Validators.required, Validators.minLength(3)]],
        favoriteGames: this.fb.array(
          [
            ['Metal Gear', Validators.required],
            ['Death Stranding', Validators.required],
          ],
          Validators.minLength(2)
        ),
      });

      newFavorite = new FormControl('', Validators.required);

      get favoriteGames(): FormArray {
        return this.myForm.get('favoriteGames') as FormArray;
      }

      onAddToFavorites(): void {
        if (this.newFavorite.invalid) return;

        const newGame = this.newFavorite.value;
        this.favoriteGames.push(this.fb.control(newGame, Validators.required));
        this.newFavorite.reset();
      }

      onDeleteFavorite(index: number): void {
        this.favoriteGames.removeAt(index);
      }

      onSubmit(): void {
        console.log(this.myForm.value);
        this.myForm.markAllAsTouched();
      }
    }
    ```

=== "dynamic-page.html"
    ```html title="src/app/reactive/pages/dynamic-page/dynamic-page.html" hl_lines="22-37 42-64"
    <p-card header="Reactivos: Dinámicos" subheader="Gestión de arrays de controles con FormArray">
      <form autocomplete="off" [formGroup]="myForm" (ngSubmit)="onSubmit()" class="form-stack">
        <!-- Nombre -->
        <div class="field-block">
          <label for="personName" style="font-weight: 600;">Nombre</label>
          <input
            pInputText
            id="personName"
            placeholder="Nombre de la persona"
            formControlName="name"
            [invalid]="formUtils.isValidField(myForm, 'name')"
          />
          @if (formUtils.isValidField(myForm, 'name')) {
            <p-message severity="error" size="small" variant="simple">
              {{ formUtils.getFieldError(myForm, 'name') }}
            </p-message>
          }
        </div>

        <!-- Añadir favorito con p-inputgroup -->
        <div class="field-block">
          <label style="font-weight: 600;">Añadir juego favorito</label>
          <p-inputgroup>
            <input
              pInputText
              placeholder="Ej.: Elden Ring"
              [formControl]="newFavorite"
              (keydown.enter)="onAddToFavorites(); $event.preventDefault()"
            />
            <p-button
              type="button"
              label="Añadir"
              icon="pi pi-plus"
              (onClick)="onAddToFavorites()"
            />
          </p-inputgroup>
        </div>

        <!-- Lista dinámica con FormArray -->
        <div class="field-block" formArrayName="favoriteGames">
          <label style="font-weight: 600;">Favoritos</label>

          @for (favoriteGame of favoriteGames.controls; track $index; let i = $index) {
            <div class="field-block">
              <p-inputgroup>
                <input
                  pInputText
                  [formControlName]="i"
                  [invalid]="formUtils.isValidFieldInArray(favoriteGames, i)"
                />
                <p-button
                  type="button"
                  icon="pi pi-trash"
                  severity="danger"
                  [outlined]="true"
                  (onClick)="onDeleteFavorite(i)"
                />
              </p-inputgroup>

              @if (formUtils.isValidFieldInArray(favoriteGames, i)) {
                <p-message severity="error" size="small" variant="simple">
                  {{ formUtils.getFieldErrorInArray(favoriteGames, i) }}
                </p-message>
              }
            </div>
          }

          @if (formUtils.isValidField(myForm, 'favoriteGames')) {
            <p-message severity="error" size="small" variant="simple">
              Debe tener al menos 2 juegos.
            </p-message>
          }
        </div>

        <div class="form-actions">
          <p-button type="submit" label="Guardar" icon="pi pi-save" />
        </div>
      </form>
    </p-card>

    <div style="margin-top: 1.5rem;">
      <p-card header="Depuración FormArray">
        <div class="debug-grid">
          <div>
            <strong>Valid</strong>
            <pre>{{ myForm.valid | json }}</pre>
          </div>
          <div>
            <strong>Value</strong>
            <pre>{{ myForm.value | json }}</pre>
          </div>
          <div>
            <strong>Errores en favoriteGames</strong>
            <pre>{{ myForm.controls['favoriteGames'].errors | json }}</pre>
          </div>
        </div>
      </p-card>
    </div>
    ```

!!! info "📖 Profundiza en el Manual de Referencia"
    Tienes otros ejemplos de `FormArray` de objetos complejos en **[Manual 12: `FormArray` y Ejemplos Guiados](manual/12-formularios.md#formarray)**.

---

### 📝 Tarea Práctica 2: Evitar juegos duplicados en `DynamicPage`

Mejora `onAddToFavorites()` para que:
1. Limpie espacios laterales (`trim()`). Si queda vacío, no añada nada.
2. Compruebe si el título ya existe dentro de `this.favoriteGames.value` (insensible a mayúsculas). Si ya está repetido, asigna `this.newFavorite.setErrors({ duplicate: true })` y muestra un `<p-message severity="warn">` debajo de la caja de añadir.

??? success "Solución Tarea 2 (desplegar para comprobar)"
    ```typescript title="src/app/reactive/pages/dynamic-page/dynamic-page.ts"
      onAddToFavorites(): void {
        const rawValue = (this.newFavorite.value ?? '').trim();
        if (!rawValue) return;

        const currentGames = (this.favoriteGames.value as string[]).map((g) =>
          g.trim().toLowerCase()
        );

        if (currentGames.includes(rawValue.toLowerCase())) {
          this.newFavorite.setErrors({ duplicate: true });
          return;
        }

        this.favoriteGames.push(this.fb.control(rawValue, Validators.required));
        this.newFavorite.reset();
      }
    ```

    ```html title="dynamic-page.html (aviso debajo de p-inputgroup)"
    @if (newFavorite.hasError('duplicate')) {
      <p-message severity="warn" size="small" variant="simple">
        Ese juego ya está en tu lista de favoritos.
      </p-message>
    }
    ```

---

## 6. Checklist y Autoevaluación

- [ ] `primeng`, `@primeuix/themes` (Aura) y `primeicons` instalados y configurados en `app.config.ts` y `styles.css`.
- [ ] `SideMenu` renderiza `<p-menu [model]="menuItems" />` con rutas perezosas e iconos `PrimeIcons`.
- [ ] `BasicPage` muestra bordes rojos `[invalid]`, `<p-message>`, `<p-toast />` al guardar y etiquetas `<p-tag>` de estado.
- [ ] `DynamicPage` añade/elimina controles en `FormArray` con `<p-inputgroup>` y bloquea el envío al pulsar ++enter++.

??? question "Autoevaluación rápida: ¿Qué ventaja tiene vincular `[invalid]="formUtils.isValidField(myForm, 'name')"` en los componentes PrimeNG?"
    Centraliza en una sola regla (`errors && touched`) cuándo debe activarse el estilo visual de error de PrimeNG (borde rojo y texto de error del tema Aura), evitando que el formulario aparezca marcado en rojo nada más cargar la página antes de que el usuario interactúe con los campos.

??? question "Autoevaluación rápida: ¿Para qué sirve `provideAnimationsAsync()` en `app.config.ts` al instalar PrimeNG?"
    Habilita las animaciones de Angular de forma perezosa (*lazy*) sin aumentar el tamaño inicial del paquete, permitiendo que componentes como `<p-toast>`, `<p-select>` o `<p-password>` ejecuten sus transiciones suaves de apertura y cierre.
