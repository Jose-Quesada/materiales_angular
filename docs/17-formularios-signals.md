---
icon: lucide/sparkles
title: 17. FormulariosApp - Signal Forms (Angular 22)
---

# Sección 17: Formularios Modernos con Señales — Signal Forms + PrimeNG (Angular 22)

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-signals">Signal Forms</span>
  <span class="badge badge-pro">PrimeNG · Aura</span>
  <span class="badge badge-standalone">@angular/forms/signals</span>
</div>

En las dos unidades anteriores construiste **FormulariosApp** con **Reactive Forms** y **PrimeNG (tema Aura)**. En **Angular 22**, existe además una API oficial estable completamente basada en señales: **Angular Signal Forms** (`@angular/forms/signals`).

En esta unidad migramos las pantallas de **FormulariosApp** a **Signal Forms** conservando la estética profesional de **PrimeNG Aura** para que domines ambos enfoques y sepas elegir en proyectos reales.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `06-reactive-forms-app` (Migración comparativa a `@angular/forms/signals` manteniendo PrimeNG Aura).
* **Stack Tecnológico:** `signal()`, `form()`, `FormField` (`[formField]`), reglas declarativas (`required`, `minLength`, `min`, `email`, `pattern`), esquemas dinámicos (`applyEach`), validación reactiva (`validate`, `when`, `validateAsync`, `debounce`), `submit()`, y componentes PrimeNG (`Card`, `FloatLabel`, `InputText`, `InputGroup`, `Button`, `Message`, `Tag`).
* **Ventaja principal:** **cero suscripciones RxJS** que limpiar y **cero `FormArray`** manuales.

![Comparativa arquitectónica entre Reactive Forms y Signal Forms de Angular 22](assets/images/formularios-reactive-vs-signals.svg)

!!! info "📖 Referencias Oficiales de Consulta"
    * **Manual de Referencia:** [12. Sección 3 — Signal Forms](manual/12-formularios.md#seccion-3-signal-forms-el-estandar-moderno-de-formularios-reactivos-estable-en-angular-22)
    * **Guía oficial Angular:** [Signal Forms (`angular.dev`)](https://angular.dev/guide/forms/signals/overview) · **Documentación PrimeNG:** [PrimeNG InputText](https://primeng.org/inputtext) · [PrimeNG Message](https://primeng.org/message)

---

## 1. ¿Cómo Funcionan los Signal Forms desde Cero?

Mientras que Reactive Forms guarda una copia del estado dentro de `FormGroup` y te obliga a sincronizarlo con tus datos, ==**Signal Forms separa limpiamente dos capas**==:

1. **Tu modelo de estado (`signal()`):** un único `signal({ ... })` con los datos reales del formulario.
2. **El árbol de formulario y esquema (`form(modelo, (schemaPath) => ...)`):** una función declarativa donde defines todas las reglas de validación (`required`, `minLength`, `validate`, `applyEach`...) en un único bloque.
3. **La directiva `[formField]` en HTML:** conecta cada `<input>` (incluidos inputs nativos con **`pInputText`** de PrimeNG) directamente con una propiedad tipada (`productForm.name`), con autocompletado y detección de errores automática.

!!! warning "Regla de oro inicial en Signal Forms"
    Inicializa **siempre** todas las propiedades del modelo con valores concretos válidos (`''`, `0`, `false`, `[]`), **nunca con `null` ni `undefined`**, para que TypeScript infiera exactamente el tipo de cada campo.

!!! note "Compatibilidad entre PrimeNG y `[formField]` (consejo práctico)"
    * **Inputs nativos estilizados (`<input pInputText [formField]="..." />`):** funcionan directamente porque `pInputText` es una directiva de estilo sobre el `<input>` estándar del navegador y admite `[invalid]` de forma nativa.
    * **Controles compuestos (`p-inputnumber`, `p-toggleswitch`, `p-select`):** PrimeNG 22 ha ido incorporando soporte directo de `[formField]`, pero si usas una versión ligeramente anterior o algún control complejo todavía espera `NgControl`/`ngModel`, siempre puedes sincronizar la señal directamente con `[(ngModel)]` o envolverlo con estilo PrimeNG sobre controles nativos.

---

## 2. Migrando `BasicPage` a Signal Forms + PrimeNG

Observa lo limpio que queda `BasicPage` combinando `<p-card>`, `<p-floatlabel>`, `pInputText`, `<p-message>`, `<p-button>` y `<p-tag>` con `form()` y `submit()`:

=== "basic-signal-page.ts"
    ```typescript title="basic-signal-page.ts" hl_lines="11 26-34 37-42 44-50"
    import { JsonPipe } from '@angular/common';
    import { Component, inject, signal } from '@angular/core';
    import {
      form,
      FormField,
      min,
      minLength,
      required,
      submit,
    } from '@angular/forms/signals';
    import { MessageService } from 'primeng/api';
    import { ButtonModule } from 'primeng/button';
    import { CardModule } from 'primeng/card';
    import { FloatLabelModule } from 'primeng/floatlabel';
    import { InputTextModule } from 'primeng/inputtext';
    import { MessageModule } from 'primeng/message';
    import { TagModule } from 'primeng/tag';

    @Component({
      selector: 'app-basic-signal-page',
      imports: [
        JsonPipe,
        FormField, // (1)!
        CardModule,
        FloatLabelModule,
        InputTextModule,
        MessageModule,
        ButtonModule,
        TagModule,
      ],
      templateUrl: './basic-signal-page.html',
    })
    export class BasicSignalPage {
      private messageService = inject(MessageService);

      // 1. Modelo único de datos en una Signal escribible
      productModel = signal({
        name: '',
        price: 0,
        inStorage: 0,
      });

      // 2. Formulario tipado + esquema declarativo de validaciones
      productForm = form(this.productModel, (schemaPath) => {
        required(schemaPath.name, { message: 'El nombre es obligatorio' });
        minLength(schemaPath.name, 3, { message: 'Mínimo 3 caracteres' });

        required(schemaPath.price, { message: 'El precio es obligatorio' });
        min(schemaPath.price, 10, { message: 'Valor mínimo de 10' });

        required(schemaPath.inStorage);
        min(schemaPath.inStorage, 0, { message: 'No puede ser negativo' });
      });

      async onSave(event: Event): Promise<void> {
        event.preventDefault();

        // submit() marca todo como touched automáticamente y evita envíos duplicados
        await submit(this.productForm, async () => { // (2)!
          this.messageService.add({
            severity: 'success',
            summary: 'Producto guardado',
            detail: `${this.productModel().name} registrado con Signal Forms`,
          });

          this.productModel.set({ name: '', price: 0, inStorage: 0 });
        });
      }
    }
    ```

    1. Sustituimos `ReactiveFormsModule` por `FormField` de `@angular/forms/signals`, manteniendo los mismos componentes visuales de PrimeNG.
    2. `submit(formulario, async () => ...)` valida antes de ejecutar la función de envío y marca todos los campos como `touched`.

=== "basic-signal-page.html"
    ```html title="basic-signal-page.html" hl_lines="9-10 15-19 29-30 47-48"
    <p-card header="Signal Forms: Básicos" subheader="Mismo aspecto PrimeNG Aura sin FormBuilder">
      <form (submit)="onSave($event)" class="form-stack">
        <!-- Producto con FloatLabel + [invalid] -->
        <div class="field-block">
          <p-floatlabel variant="on">
            <input
              pInputText
              id="sigName"
              [formField]="productForm.name"
              [fluid]="true"
              [invalid]="productForm.name().invalid() && productForm.name().touched()"
            />
            <label for="sigName">Nombre del producto</label>
          </p-floatlabel>

          @if (productForm.name().invalid() && productForm.name().touched()) {
            @for (err of productForm.name().errors(); track err) {
              <p-message severity="error" size="small" variant="simple">
                {{ err.message }}
              </p-message>
            }
          }
        </div>

        <!-- Precio -->
        <div class="field-block">
          <label for="sigPrice" style="font-weight: 600;">Precio (€)</label>
          <input
            pInputText
            id="sigPrice"
            type="number"
            [formField]="productForm.price"
            [fluid]="true"
            [invalid]="productForm.price().invalid() && productForm.price().touched()"
          />

          @if (productForm.price().invalid() && productForm.price().touched()) {
            @for (err of productForm.price().errors(); track err) {
              <p-message severity="error" size="small" variant="simple">
                {{ err.message }}
              </p-message>
            }
          }
        </div>

        <!-- Existencias -->
        <div class="field-block">
          <label for="sigStock" style="font-weight: 600;">Existencias</label>
          <input
            pInputText
            id="sigStock"
            type="number"
            [formField]="productForm.inStorage"
            [fluid]="true"
            [invalid]="productForm.inStorage().invalid() && productForm.inStorage().touched()"
          />

          @if (productForm.inStorage().invalid() && productForm.inStorage().touched()) {
            @for (err of productForm.inStorage().errors(); track err) {
              <p-message severity="error" size="small" variant="simple">
                {{ err.message }}
              </p-message>
            }
          }
        </div>

        <div class="form-actions">
          <p-button
            type="submit"
            label="Guardar"
            icon="pi pi-save"
            [loading]="productForm().submitting()"
          />
        </div>
      </form>
    </p-card>

    <div style="margin-top: 1.5rem;">
      <p-card header="Modelo Reactivo en Vivo">
        <div class="debug-tags">
          <p-tag
            [value]="'VALID: ' + productForm().valid()"
            [severity]="productForm().valid() ? 'success' : 'danger'"
          />
          <p-tag
            [value]="'TOUCHED: ' + productForm().touched()"
            [severity]="productForm().touched() ? 'info' : 'secondary'"
          />
        </div>
        <pre>{{ productModel() | json }}</pre>
      </p-card>
    </div>
    ```

=== "Comparativa directa con Reactive Forms"
    * **Menos código repetitivo:** desaparece `FormUtils.getTextError()` porque cada regla (`required`, `minLength`, `min`) define su propio `{ message: '...' }`.
    * **Tipado total:** si escribes `productForm.nombre`, TypeScript falla al instante en lugar de fallar silenciosamente en tiempo de ejecución como `formControlName="nombre"`.

---

## 3. Formularios Dinámicos sin `FormArray`: Arrays Reactivos + `applyEach()`

Con **Signal Forms**, añadir o eliminar juegos favoritos consiste en actualizar el array dentro de `dynamicModel` con `.update(...)`. **`applyEach()`** se encarga automáticamente de aplicar reglas a cada elemento presente, manteniendo la misma interfaz con `<p-inputgroup>` y `<p-button>`.

### 📝 Tarea Práctica 1: Implementar `DynamicSignalPage` con PrimeNG + `applyEach`

Crea el equivalente a `DynamicPage` usando Signal Forms y componentes PrimeNG (`p-card`, `p-inputgroup`, `pInputText`, `p-button`, `p-message`):
1. Define `dynamicModel = signal({ name: '', favoriteGames: ['Metal Gear', 'Death Stranding'] })`.
2. Usa **`applyEach(schemaPath.favoriteGames, (gamePath) => ...)`** para exigir que ningún juego quede vacío y **`validate(schemaPath.favoriteGames, ...)`** para exigir mínimo 2 juegos.
3. Implementa `addFavorite()` y `removeFavorite(index: number)` actualizando `dynamicModel` de forma inmutable.

??? success "Solución Tarea 1 (desplegar para comprobar)"
    === "dynamic-signal-page.ts"
        ```typescript title="dynamic-signal-page.ts" hl_lines="37-46 54-65"
        import { JsonPipe } from '@angular/common';
        import { Component, signal } from '@angular/core';
        import {
          applyEach,
          form,
          FormField,
          minLength,
          required,
          validate,
        } from '@angular/forms/signals';
        import { ButtonModule } from 'primeng/button';
        import { CardModule } from 'primeng/card';
        import { InputGroupModule } from 'primeng/inputgroup';
        import { InputTextModule } from 'primeng/inputtext';
        import { MessageModule } from 'primeng/message';

        @Component({
          selector: 'app-dynamic-signal-page',
          imports: [
            JsonPipe,
            FormField,
            CardModule,
            InputGroupModule,
            InputTextModule,
            ButtonModule,
            MessageModule,
          ],
          templateUrl: './dynamic-signal-page.html',
        })
        export class DynamicSignalPage {
          newFavorite = signal('');

          dynamicModel = signal({
            name: '',
            favoriteGames: ['Metal Gear', 'Death Stranding'],
          });

          dynamicForm = form(this.dynamicModel, (schemaPath) => {
            required(schemaPath.name, { message: 'El nombre es obligatorio' });
            minLength(schemaPath.name, 3, { message: 'Mínimo 3 caracteres' });

            applyEach(schemaPath.favoriteGames, (gamePath) => {
              required(gamePath, { message: 'El juego no puede quedar vacío' });
            });

            validate(schemaPath.favoriteGames, ({ value }) =>
              value().length >= 2
                ? null
                : { kind: 'minGames', message: 'Debe tener al menos 2 juegos.' }
            );
          });

          addFavorite(): void {
            const game = this.newFavorite().trim();
            if (!game) return;

            this.dynamicModel.update((m) => ({
              ...m,
              favoriteGames: [...m.favoriteGames, game],
            }));
            this.newFavorite.set('');
          }

          removeFavorite(index: number): void {
            this.dynamicModel.update((m) => ({
              ...m,
              favoriteGames: m.favoriteGames.filter((_, i) => i !== index),
            }));
          }
        }
        ```

    === "dynamic-signal-page.html"
        ```html title="dynamic-signal-page.html"
        <p-card header="Signal Forms: Dinámicos" subheader="Listas dinámicas con applyEach() y PrimeNG InputGroup">
          <div class="form-stack">
            <div class="field-block">
              <label style="font-weight: 600;">Nombre</label>
              <input
                pInputText
                [formField]="dynamicForm.name"
                [invalid]="dynamicForm.name().invalid() && dynamicForm.name().touched()"
              />
            </div>

            <div class="field-block">
              <label style="font-weight: 600;">Añadir juego</label>
              <p-inputgroup>
                <input
                  pInputText
                  placeholder="Ej.: Elden Ring"
                  [value]="newFavorite()"
                  #txtFav
                  (input)="newFavorite.set(txtFav.value)"
                  (keydown.enter)="addFavorite(); $event.preventDefault()"
                />
                <p-button
                  type="button"
                  label="Añadir"
                  icon="pi pi-plus"
                  (onClick)="addFavorite()"
                />
              </p-inputgroup>
            </div>

            <div class="field-block">
              <label style="font-weight: 600;">Favoritos</label>
              @for (gameField of dynamicForm.favoriteGames; track $index; let i = $index) {
                <p-inputgroup>
                  <input
                    pInputText
                    [formField]="gameField"
                    [invalid]="gameField().invalid() && gameField().touched()"
                  />
                  <p-button
                    type="button"
                    icon="pi pi-trash"
                    severity="danger"
                    [outlined]="true"
                    (onClick)="removeFavorite(i)"
                  />
                </p-inputgroup>
              }

              @if (dynamicForm.favoriteGames().invalid()) {
                @for (err of dynamicForm.favoriteGames().errors(); track err) {
                  <p-message severity="error" size="small" variant="simple">
                    {{ err.message }}
                  </p-message>
                }
              }
            </div>
          </div>
        </p-card>

        <pre style="margin-top: 1rem;">{{ dynamicModel() | json }}</pre>
        ```

---

## 4. Validaciones Avanzadas en Signal Forms (`validate`, `when`, `debounce`, `validateAsync`)

* **Validación síncrona (`notStrider`):** `validate(path.username, ({ value }) => ...)`
* **Validación cruzada (*Cross-Field*):** `valueOf(path.password)` dentro de `validate(path.password2, ({ value, valueOf }) => ...)`.
* **Validación condicional (`when`):** `required(path.notificationEmail, { when: ({ valueOf }) => valueOf(path.wantNotifications) })`.
* **Validación asíncrona con Debounce:** `debounce(path.email, 400)` + `validateAsync(...)`, que activa `registerForm.email().pending()` para mostrar el spinner en `<p-iconfield>` igual que hicimos en Reactive Forms.

```typescript title="Esquema Register completo con Signal Forms" hl_lines="11 14-27 36"
registerModel = signal({
  name: '',
  email: '',
  username: '',
  password: '',
  password2: '',
});

registerForm = form(this.registerModel, (path) => {
  required(path.name, { message: 'El nombre es obligatorio' });
  pattern(path.name, /^([a-zA-Z]+) ([a-zA-Z]+)$/, {
    message: 'Introduce nombre y apellidos',
  });

  required(path.email, { message: 'El correo es obligatorio' });
  email(path.email, { message: 'Correo electrónico no válido' });
  debounce(path.email, 400);
  validateAsync(path.email, {
    params: ({ value }) => value(),
    factory: (emailParam) =>
      resource({
        params: () => emailParam(),
        loader: async ({ params }) => {
          if (!params) return null;
          await new Promise((r) => setTimeout(r, 1000));
          return params.toLowerCase() === 'hola@mundo.com'
            ? { kind: 'emailTaken', message: 'El correo ya está en uso' }
            : null;
        },
      }),
  });

  validate(path.username, ({ value }) =>
    value().trim().toLowerCase() === 'strider'
      ? { kind: 'noStrider', message: 'El usuario strider está reservado' }
      : null
  );

  // Validación cruzada reactiva con valueOf()
  validate(path.password2, ({ value, valueOf }) =>
    value() === valueOf(path.password)
      ? null
      : { kind: 'passwordsNotEqual', message: 'Las contraseñas no coinciden' }
  );
});
```

---

### 📝 Tarea Práctica 2: `SwitchesSignalPage` con regla condicional `when` y PrimeNG

Crea un formulario con Signal Forms dentro de `<p-card header="Preferencias con Signal Forms">` para el modelo `{ gender: 'M', wantNotifications: true, notificationEmail: '', termsAndConditions: false }` donde:
1. `termsAndConditions` sea obligatorio en `true` usando `validate(...)`.
2. `notificationEmail` (`pInputText`) sea **obligatorio y de formato email válido únicamente cuando `wantNotifications` sea `true`** usando `{ when: ({ valueOf }) => valueOf(...) }`.

??? success "Solución Tarea 2 (desplegar para comprobar)"
    ```typescript title="switches-signal-page.ts"
    import { JsonPipe } from '@angular/common';
    import { Component, signal } from '@angular/core';
    import { email, form, FormField, required, validate } from '@angular/forms/signals';
    import { CardModule } from 'primeng/card';
    import { InputTextModule } from 'primeng/inputtext';
    import { MessageModule } from 'primeng/message';

    @Component({
      selector: 'app-switches-signal-page',
      imports: [JsonPipe, FormField, CardModule, InputTextModule, MessageModule],
      template: `
        <p-card header="Preferencias con Signal Forms">
          <form class="form-stack">
            <label style="display: flex; align-items: center; gap: 0.5rem;">
              <input type="checkbox" [formField]="settingsForm.wantNotifications" />
              Quiero recibir notificaciones
            </label>

            @if (settingsModel().wantNotifications) {
              <div class="field-block">
                <input
                  pInputText
                  type="email"
                  placeholder="Email de notificaciones"
                  [formField]="settingsForm.notificationEmail"
                  [invalid]="settingsForm.notificationEmail().invalid() && settingsForm.notificationEmail().touched()"
                />
                @if (settingsForm.notificationEmail().invalid() && settingsForm.notificationEmail().touched()) {
                  @for (err of settingsForm.notificationEmail().errors(); track err) {
                    <p-message severity="error" size="small" variant="simple">
                      {{ err.message }}
                    </p-message>
                  }
                }
              </div>
            }

            <label style="display: flex; align-items: center; gap: 0.5rem;">
              <input type="checkbox" [formField]="settingsForm.termsAndConditions" />
              Acepto los términos y condiciones
            </label>
          </form>
        </p-card>
        <pre style="margin-top: 1rem;">{{ settingsModel() | json }}</pre>
      `,
    })
    export class SwitchesSignalPage {
      settingsModel = signal({
        gender: 'M',
        wantNotifications: true,
        notificationEmail: '',
        termsAndConditions: false,
      });

      settingsForm = form(this.settingsModel, (path) => {
        required(path.notificationEmail, {
          message: 'El email es obligatorio si activas las notificaciones',
          when: ({ valueOf }) => valueOf(path.wantNotifications) === true,
        });

        email(path.notificationEmail, { message: 'Formato de correo no válido' });

        validate(path.termsAndConditions, ({ value }) =>
          value() === true
            ? null
            : { kind: 'requiredTrue', message: 'Debes aceptar las condiciones' }
        );
      });
    }
    ```

---

## 5. Criterio Profesional: ¿Cuándo elegir Reactive Forms o Signal Forms?

| Criterio | Reactive Forms (`ReactiveFormsModule`) | Signal Forms (`@angular/forms/signals`) |
| :--- | :--- | :--- |
| **Proyectos existentes / empresa** | Estándar actual y compatibilidad total con cualquier librería UI. | Ideal para proyectos nuevos en **Angular 22** 100 % Zoneless. |
| **Tipado y refactorización** | `FormControlName` es un string; requiere cuidado al renombrar. | Tipado estricto: si renombras una propiedad, TypeScript avisa al instante. |
| **Controles personalizados** | Obliga a implementar `ControlValueAccessor`. | Basta con recibir señales o `model()`. |
| **Arrays y validaciones cruzadas** | Requiere `FormArray` imperativo y `AbstractControl`. | Inmutabilidad directa sobre `signal()` + `applyEach()` y `valueOf()`. |

- [ ] Comprendo cómo declarar un modelo sin `null`/`undefined` y enlazarlo con `[formField]` y `pInputText`.
- [ ] Sé validar arrays dinámicos con `applyEach()` y reglas condicionales con `when` / `valueOf()`.
- [ ] Sé combinar componentes visuales de PrimeNG con ambos enfoques de formularios.

??? question "Autoevaluación rápida: ¿Por qué en Signal Forms NO debemos inicializar un campo string con `null` en la señal del modelo?"
    Porque Signal Forms deduce el esquema de tipos y el enlace bidireccional `[formField]` directamente a partir del valor inicial de la `signal()`. Si pones `name: null`, TypeScript inferirá `null` en lugar de `string`. Inicializa siempre con `''`, `0`, `false` o `[]`.
