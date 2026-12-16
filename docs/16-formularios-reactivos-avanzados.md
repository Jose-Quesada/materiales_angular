---
icon: lucide/shield-check
title: 16. FormulariosApp - Validaciones y Selectores
---

# Sección 16: FormulariosApp — Validaciones Personalizadas, PrimeNG Avanzado y Selectores Anidados

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-pro">PrimeNG Password &amp; Select</span>
  <span class="badge badge-warning">RxJS · switchMap · combineLatest</span>
  <span class="badge badge-signals">effect + onCleanup</span>
</div>

En la sección anterior instalamos **PrimeNG (tema Aura)** y construimos los formularios básicos y dinámicos de **FormulariosApp**. Ahora incorporamos componentes especializados de PrimeNG (**`RadioButton`**, **`ToggleSwitch`**, **`Checkbox`**, **`Password`** con indicador de fortaleza, **`IconField`** con spinner asíncrono y **`Select`** con buscador integrado) junto a **validaciones personalizadas y selectores en cascada contra REST Countries v5**.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `06-reactive-forms-app` (`SwitchesPage`, `RegisterPage`, `FormUtils` y `CountryPage`).
* **Componentes PrimeNG de esta sección:**
  * [`RadioButton`](https://primeng.org/radiobutton) (`p-radiobutton`), [`ToggleSwitch`](https://primeng.org/toggleswitch) (`p-toggleswitch`), [`Checkbox`](https://primeng.org/checkbox) (`p-checkbox`)
  * [`Password`](https://primeng.org/password) (`p-password`), [`IconField` e `InputIcon`](https://primeng.org/iconfield), [`Select`](https://primeng.org/select) (`p-select`)
* **Stack Angular & RxJS:** `Validators.requiredTrue`, `Validators.pattern`, `AbstractControl`, `ValidationErrors`, validadores asíncronos (`PENDING`), `@Service()`, `HttpClient` + `HttpHeaders`, `valueChanges`, `tap`, `filter`, `switchMap`, `combineLatest`, `effect((onCleanup) => ...)`.
* **Código Fuente Base de Referencia:** [GitHub - DevTalles FormulariosApp (fin-seccion-15)](https://github.com/DevTalles-corp/angular-reactive-forms/tree/fin-seccion-15) *(adaptado a **PrimeNG Aura**, Angular 22 y REST Countries v5)*.

!!! info "📖 Referencias Oficiales de Consulta"
    * **Manual de Referencia:** [Validadores personalizados](manual/12-formularios.md#validadores-personalizados) · [Validación Cross-Field](manual/12-formularios.md#formularios-con-cross-field-validation)
    * **Documentación Oficial PrimeNG:** [Select](https://primeng.org/select) · [Password](https://primeng.org/password) · [ToggleSwitch](https://primeng.org/toggleswitch) · [Checkbox](https://primeng.org/checkbox)

---

## 1. Radios, Switches y Checkboxes con PrimeNG (`SwitchesPage`)

En `SwitchesPage` usamos tres controles específicos de PrimeNG:

1. **`<p-radiobutton>` (`RadioButtonModule`):** todos los radios del mismo grupo comparten `formControlName="gender"`, pero cada uno tiene un `value` propio (`"M"` o `"F"`).
2. **`<p-toggleswitch>` (`ToggleSwitchModule`):** interruptor moderno para opciones booleanas (`wantNotifications`). *(Nota: en versiones antiguas de PrimeNG se llamaba `p-inputswitch`; el componente actual oficial es `p-toggleswitch`).*
3. **`<p-checkbox>` (`CheckboxModule`):** para un único booleano de aceptación (`true`/`false`), es **imprescindible añadir `[binary]="true"`** (si se omite, PrimeNG espera un array de valores marcados en lugar de un booleano). Además exigimos **`Validators.requiredTrue`** en TypeScript porque `Validators.required` daría por válido el valor `false`.

=== "switches-page.ts"
    ```typescript title="src/app/reactive/pages/switches-page/switches-page.ts" hl_lines="22-26"
    import { JsonPipe } from '@angular/common';
    import { Component, inject } from '@angular/core';
    import {
      FormBuilder,
      FormGroup,
      ReactiveFormsModule,
      Validators,
    } from '@angular/forms';
    import { ButtonModule } from 'primeng/button';
    import { CardModule } from 'primeng/card';
    import { CheckboxModule } from 'primeng/checkbox';
    import { MessageModule } from 'primeng/message';
    import { RadioButtonModule } from 'primeng/radiobutton';
    import { TagModule } from 'primeng/tag';
    import { ToggleSwitchModule } from 'primeng/toggleswitch';
    import { FormUtils } from '../../../utils/form-utils';

    @Component({
      selector: 'app-switches-page',
      imports: [
        JsonPipe,
        ReactiveFormsModule,
        CardModule,
        RadioButtonModule,
        ToggleSwitchModule,
        CheckboxModule,
        ButtonModule,
        MessageModule,
        TagModule,
      ],
      templateUrl: './switches-page.html',
    })
    export class SwitchesPage {
      private fb = inject(FormBuilder);
      formUtils = FormUtils;

      myForm: FormGroup = this.fb.group({
        gender: ['M', Validators.required],
        wantNotifications: [true],
        termAndConditions: [false, Validators.requiredTrue], // (1)!
      });

      onSubmit(): void {
        this.myForm.markAllAsTouched();
        console.log(this.myForm.value);
      }
    }
    ```

    1. `Validators.requiredTrue` exige estrictamente `true`; `Validators.required` no basta para un booleano.

=== "switches-page.html"
    ```html title="src/app/reactive/pages/switches-page/switches-page.html" hl_lines="9-10 24 34 36"
    <p-card header="Reactivos: Switches y Opciones" subheader="RadioButton, ToggleSwitch y Checkbox binario">
      <form autocomplete="off" [formGroup]="myForm" (ngSubmit)="onSubmit()" class="form-stack">
        <!-- RadioButtons -->
        <div class="field-block">
          <span style="font-weight: 600;">Género</span>
          <div style="display: flex; gap: 1.5rem; margin-top: 0.25rem;">
            <div style="display: flex; align-items: center; gap: 0.5rem;">
              <p-radiobutton inputId="radioM" value="M" formControlName="gender" />
              <label for="radioM">Masculino</label>
            </div>

            <div style="display: flex; align-items: center; gap: 0.5rem;">
              <p-radiobutton inputId="radioF" value="F" formControlName="gender" />
              <label for="radioF">Femenino</label>
            </div>
          </div>
        </div>

        <!-- ToggleSwitch -->
        <div style="display: flex; align-items: center; gap: 0.75rem;">
          <p-toggleswitch inputId="wantNotif" formControlName="wantNotifications" />
          <label for="wantNotif" style="font-weight: 500;">
            Quiero recibir notificaciones
          </label>
        </div>

        <!-- Checkbox binario obligatorio -->
        <div class="field-block">
          <div style="display: flex; align-items: center; gap: 0.6rem;">
            <p-checkbox
              inputId="terms"
              [binary]="true"
              formControlName="termAndConditions"
              [invalid]="formUtils.isValidField(myForm, 'termAndConditions')"
            />
            <label for="terms">Términos y condiciones de uso</label>
          </div>

          @if (formUtils.isValidField(myForm, 'termAndConditions')) {
            <p-message severity="error" size="small" variant="simple">
              Debes aceptar las condiciones de uso
            </p-message>
          }
        </div>

        <div class="form-actions">
          <p-button type="submit" label="Guardar" icon="pi pi-save" />
        </div>
      </form>
    </p-card>

    <div style="margin-top: 1.5rem;">
      <p-card header="Estado del Formulario">
        <div class="debug-tags">
          <p-tag
            [value]="'VALID: ' + myForm.valid"
            [severity]="myForm.valid ? 'success' : 'danger'"
          />
          <p-tag
            [value]="'GÉNERO: ' + myForm.controls['gender'].value"
            severity="info"
          />
        </div>
        <pre>{{ myForm.value | json }}</pre>
      </p-card>
    </div>
    ```

---

## 2. Formulario de Registro (`RegisterPage`) y Expresiones Regulares

### 📝 Tarea Práctica 1: Crear el formulario base de registro con PrimeNG

Construye `RegisterPage` (`register-page.ts` y `register-page.html`) dentro de `<p-card header="Registro de Usuario">` con 5 controles obligatorios (`name`, `email`, `username`, `password` y `password2`):
* Usa `pInputText` para `name`, `email` y `username`.
* Usa **`<p-password>`** (`PasswordModule`) con `[toggleMask]="true"` y `[fluid]="true"` para `password` (`[feedback]="true"` para ver el medidor de fortaleza) y `password2` (`[feedback]="false"`).
* Muestra los errores con `[invalid]` + `<p-message>` y un panel final con `<p-tag>` para `valid`, `status` y `pending`.

??? success "Solución Tarea 1 (estructura base antes de añadir regex y validadores propios)"
    === "register-page.ts (Base)"
        ```typescript title="src/app/auth/pages/register-page/register-page.ts"
        import { JsonPipe } from '@angular/common';
        import { Component, inject } from '@angular/core';
        import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
        import { ButtonModule } from 'primeng/button';
        import { CardModule } from 'primeng/card';
        import { IconFieldModule } from 'primeng/iconfield';
        import { InputIconModule } from 'primeng/inputicon';
        import { InputTextModule } from 'primeng/inputtext';
        import { MessageModule } from 'primeng/message';
        import { PasswordModule } from 'primeng/password';
        import { TagModule } from 'primeng/tag';
        import { FormUtils } from '../../../utils/form-utils';

        @Component({
          selector: 'app-register-page',
          imports: [
            JsonPipe,
            ReactiveFormsModule,
            CardModule,
            InputTextModule,
            PasswordModule,
            IconFieldModule,
            InputIconModule,
            ButtonModule,
            MessageModule,
            TagModule,
          ],
          templateUrl: './register-page.html',
        })
        export class RegisterPage {
          private fb = inject(FormBuilder);
          formUtils = FormUtils;

          myForm = this.fb.group({
            name: ['', Validators.required],
            email: ['', Validators.required],
            username: ['', [Validators.required, Validators.minLength(6)]],
            password: ['', [Validators.required, Validators.minLength(6)]],
            password2: ['', Validators.required],
          });

          onSubmit(): void {
            this.myForm.markAllAsTouched();
            console.log(this.myForm.value);
          }
        }
        ```

    === "register-page.html"
        ```html title="src/app/auth/pages/register-page/register-page.html"
        <p-card header="Registro de Usuario" subheader="Validaciones síncronas, cruzadas y asíncronas">
          <form autocomplete="off" [formGroup]="myForm" (ngSubmit)="onSubmit()" class="form-stack">
            <!-- Nombre y apellidos -->
            <div class="field-block">
              <label for="name" style="font-weight: 600;">Nombre y apellidos</label>
              <input
                pInputText
                id="name"
                placeholder="Ej.: Ana García"
                formControlName="name"
                [invalid]="formUtils.isValidField(myForm, 'name')"
              />
              @if (formUtils.isValidField(myForm, 'name')) {
                <p-message severity="error" size="small" variant="simple">
                  El campo debe incluir nombre y apellidos
                </p-message>
              }
            </div>

            <!-- Email con icono dinámico de carga PENDING -->
            <div class="field-block">
              <label for="email" style="font-weight: 600;">Email</label>
              <p-iconfield>
                <input
                  pInputText
                  id="email"
                  type="email"
                  placeholder="Correo electrónico"
                  formControlName="email"
                  [fluid]="true"
                  [invalid]="formUtils.isValidField(myForm, 'email')"
                />
                @if (myForm.controls['email'].pending) {
                  <p-inputicon styleClass="pi pi-spin pi-spinner" />
                } @else {
                  <p-inputicon styleClass="pi pi-envelope" />
                }
              </p-iconfield>
              @if (formUtils.isValidField(myForm, 'email')) {
                <p-message severity="error" size="small" variant="simple">
                  {{ formUtils.getFieldError(myForm, 'email') }}
                </p-message>
              }
            </div>

            <!-- Username -->
            <div class="field-block">
              <label for="username" style="font-weight: 600;">Nombre de usuario</label>
              <input
                pInputText
                id="username"
                placeholder="Sin espacios (mínimo 6 caracteres)"
                formControlName="username"
                [invalid]="formUtils.isValidField(myForm, 'username')"
              />
              @if (formUtils.isValidField(myForm, 'username')) {
                <p-message severity="error" size="small" variant="simple">
                  {{ formUtils.getFieldError(myForm, 'username') }}
                </p-message>
              }
            </div>

            <!-- Contraseña con medidor de fortaleza -->
            <div class="field-block">
              <label for="password" style="font-weight: 600;">Contraseña</label>
              <p-password
                inputId="password"
                formControlName="password"
                placeholder="Mínimo 6 caracteres"
                [toggleMask]="true"
                [feedback]="true"
                [fluid]="true"
                promptLabel="Introduce una contraseña"
                weakLabel="Débil"
                mediumLabel="Media"
                strongLabel="Segura"
                [invalid]="formUtils.isValidField(myForm, 'password')"
              />
              @if (formUtils.isValidField(myForm, 'password')) {
                <p-message severity="error" size="small" variant="simple">
                  {{ formUtils.getFieldError(myForm, 'password') }}
                </p-message>
              }
            </div>

            <!-- Confirmar contraseña -->
            <div class="field-block">
              <label for="password2" style="font-weight: 600;">Confirmar contraseña</label>
              <p-password
                inputId="password2"
                formControlName="password2"
                placeholder="Repite la contraseña"
                [toggleMask]="true"
                [feedback]="false"
                [fluid]="true"
                [invalid]="formUtils.isValidField(myForm, 'password2')"
              />
              @if (formUtils.isValidField(myForm, 'password2')) {
                <p-message severity="error" size="small" variant="simple">
                  {{ formUtils.getFieldError(myForm, 'password2') }}
                </p-message>
              }
            </div>

            @if (myForm.errors?.['passwordsNotEqual'] && myForm.touched) {
              <p-message severity="error" icon="pi pi-exclamation-triangle">
                Las contraseñas no son iguales
              </p-message>
            }

            <div class="form-actions">
              <p-button type="submit" label="Crear cuenta" icon="pi pi-user-plus" />
            </div>
          </form>
        </p-card>

        <div style="margin-top: 1.5rem;">
          <p-card header="Depuración de Validadores">
            <div class="debug-tags">
              <p-tag
                [value]="'STATUS: ' + myForm.status"
                [severity]="myForm.pending ? 'warn' : myForm.valid ? 'success' : 'danger'"
              />
              <p-tag
                [value]="'PENDING: ' + myForm.pending"
                [severity]="myForm.pending ? 'warn' : 'secondary'"
              />
            </div>
            <pre>{{ myForm.value | json }}</pre>
          </p-card>
        </div>
        ```

### 2.1. Expresiones regulares (*Patterns*) explicadas desde cero

`Validators.email` de Angular es muy permisivo (da por válido `a@b` sin dominio `.com`/`.es`). Combinamos **`Validators.pattern(...)`** con constantes reutilizables en `FormUtils`:

| Constante en `FormUtils` | Patrón | Qué exige exactamente |
| :--- | :--- | :--- |
| **`namePattern`** | `'([a-zA-Z]+) ([a-zA-Z]+)'` | Dos palabras separadas por un espacio (`Nombre Apellido`). |
| **`emailPattern`** | `'^[a-z0-9._%+-]+@[a-z0-9.-]+\\.[a-z]{2,4}$'` | Inicio (`^`), usuario válido, `@`, dominio, punto literal (`\\.`), extensión de 2 a 4 letras y fin (`$`). |
| **`notOnlySpacesPattern`** | `'^[a-zA-Z0-9]+$'` | Solo letras y números de principio (`^`) a fin (`$`), sin espacios. |

---

## 3. Validaciones Personalizadas: Síncronas, Cruzadas y Asíncronas

==Un validador en Angular es una función que recibe un `AbstractControl` y devuelve **`null` si es válido** o un objeto `{ claveError: true }` si falla==:

1. **Validación cruzada (`isFieldOneEqualFieldTwo`):** se pasa como segundo argumento de opciones de `this.fb.group({ ... }, { validators: [...] })`.
2. **Validación síncrona (`notStrider`):** prohíbe usar `'strider'` como nombre de usuario.
3. **Validación asíncrona (`checkingServerResponse`):** va en la **tercera posición** del array del control (`[valor, [sync], [async]]`). Mientras espera la respuesta (2,5 segundos), `myForm.controls['email'].pending` vale `true`, haciendo girar automáticamente el icono `pi pi-spin pi-spinner` dentro de `<p-iconfield>`!

=== "form-utils.ts (Completo)"
    ```typescript title="src/app/utils/form-utils.ts" hl_lines="14-16 33-46 76-102"
    import {
      AbstractControl,
      FormArray,
      FormGroup,
      ValidationErrors,
    } from '@angular/forms';

    async function sleep(): Promise<boolean> {
      return new Promise((resolve) => setTimeout(() => resolve(true), 2500));
    }

    export class FormUtils {
      // Expresiones regulares reutilizables
      static namePattern = '([a-zA-Z]+) ([a-zA-Z]+)';
      static emailPattern = '^[a-z0-9._%+-]+@[a-z0-9.-]+\\.[a-z]{2,4}$';
      static notOnlySpacesPattern = '^[a-zA-Z0-9]+$';

      static getTextError(errors: ValidationErrors): string | null {
        for (const key of Object.keys(errors)) {
          switch (key) {
            case 'required':
              return 'Este campo es obligatorio';
            case 'minlength':
              return `Mínimo de ${errors['minlength'].requiredLength} caracteres.`;
            case 'min':
              return `Valor mínimo de ${errors['min'].min}`;
            case 'max':
              return `Valor máximo permitido: ${errors['max'].max}`;
            case 'email':
              return 'El valor introducido no es un correo electrónico válido';
            case 'emailTaken':
              return 'El correo electrónico ya está en uso por otro usuario';
            case 'noStrider':
              return 'No se puede usar "strider" como nombre de usuario';
            case 'pattern':
              if (errors['pattern'].requiredPattern === FormUtils.emailPattern) {
                return 'El formato no corresponde a un correo electrónico válido';
              }
              return 'Error de formato según la expresión regular';
            default:
              return `Error de validación no controlado (${key})`;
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

      // 1. Validador cruzado (Cross-Field)
      static isFieldOneEqualFieldTwo(field1: string, field2: string) {
        return (formGroup: AbstractControl): ValidationErrors | null => {
          const field1Value = formGroup.get(field1)?.value;
          const field2Value = formGroup.get(field2)?.value;
          return field1Value === field2Value ? null : { passwordsNotEqual: true };
        };
      }

      // 2. Validador asíncrono (simula consulta al servidor)
      static async checkingServerResponse(
        control: AbstractControl
      ): Promise<ValidationErrors | null> {
        await sleep();
        const formValue = (control.value ?? '').trim().toLowerCase();
        return formValue === 'hola@mundo.com' ? { emailTaken: true } : null;
      }

      // 3. Validador síncrono de campo
      static notStrider(control: AbstractControl): ValidationErrors | null {
        const value = (control.value ?? '').trim().toLowerCase();
        return value === 'strider' ? { noStrider: true } : null;
      }
    }
    ```

=== "register-page.ts (Completo)"
    ```typescript title="src/app/auth/pages/register-page/register-page.ts" hl_lines="7 11-13 21 28 35"
    // Sustituye la definición de myForm en RegisterPage:
      myForm = this.fb.group(
        {
          name: [
            '',
            [Validators.required, Validators.pattern(FormUtils.namePattern)],
          ],
          email: [
            '',
            [Validators.required, Validators.pattern(FormUtils.emailPattern)],
            [FormUtils.checkingServerResponse], // 3.ª posición = async
          ],
          username: [
            '',
            [
              Validators.required,
              Validators.minLength(6),
              Validators.pattern(FormUtils.notOnlySpacesPattern),
              FormUtils.notStrider,
            ],
          ],
          password: ['', [Validators.required, Validators.minLength(6)]],
          password2: ['', Validators.required],
        },
        {
          validators: [
            FormUtils.isFieldOneEqualFieldTwo('password', 'password2'),
          ],
        }
      );
    ```

---

### 📝 Tarea Práctica 2: Validador parametrizable (*Validator Factory*)

Crea en `FormUtils` un método **`noReservedUsernames(blocked: string[])`** que devuelva una función validadora capaz de bloquear cualquiera de los nombres recibidos (p. ej. `['admin', 'root', 'strider']`) devolviendo `{ reservedUsername: true }` y añadiendo su mensaje a `getTextError()`.

??? success "Solución Tarea 2 (desplegar para comprobar)"
    ```typescript title="src/app/utils/form-utils.ts"
      static noReservedUsernames(blocked: string[]) {
        const normalized = blocked.map((name) => name.trim().toLowerCase());

        return (control: AbstractControl): ValidationErrors | null => {
          const value = (control.value ?? '').trim().toLowerCase();
          return normalized.includes(value) ? { reservedUsername: true } : null;
        };
      }
    ```

    En `getTextError()`:

    ```typescript
        case 'reservedUsername':
          return 'Ese nombre de usuario está reservado por el sistema';
    ```

---

## 4. Selectores Anidados con `<p-select>`, RxJS y REST Countries v5 (`CountryPage`)

En `CountryPage` encadenamos **tres selectores dependientes** (*Continente → País → Fronteras*) usando el componente **`<p-select>`** (`SelectModule`) de PrimeNG, que añade **buscador instantáneo (`[filter]="true"`)**, botón para limpiar (`[showClear]="true"`) e **indicador de carga (`[loading]`)** mientras llegan los datos desde **REST Countries API v5**.

![Pipeline reactivo de los tres selectores anidados en CountryPage](assets/images/formularios-selectores-pipeline.svg)

!!! warning "⚠️ Adaptación a REST Countries API v5"
    Usamos **`REST Countries API v5`** (`https://api.restcountries.com/countries/v5`) igual que en **CountryApp** (Sección 10), leyendo `environment.restCountriesApiUrl` y `environment.restCountriesApiKey` (con `localhost` autorizado en *CORS Allowed Origins* o el `proxy.conf.json` activo).

### 4.1. Contratos de datos y `CountryService` con `combineLatest`

=== "country.interface.ts"
    ```typescript title="src/app/country/interfaces/country.interface.ts"
    /** Modelo simplificado para rellenar los selectores <p-select>. */
    export interface CountryOption {
      cca3: string;
      name: string;
      borders: string[];
    }

    export interface RESTCountriesV5Response {
      data: {
        objects: RESTCountryV5[];
      };
    }

    export interface RESTCountryV5 {
      codes: {
        alpha_3: string;
      };
      names: {
        common: string;
        translations?: Record<string, { common: string }>;
      };
      borders?: string[];
    }
    ```

=== "country.service.ts"
    ```typescript title="src/app/country/services/country.service.ts" hl_lines="18-22 33-34 45 55-63"
    import { HttpClient, HttpHeaders } from '@angular/common/http';
    import { inject, Service } from '@angular/core';
    import { combineLatest, map, Observable, of } from 'rxjs';
    import { environment } from '../../../environments/environment';
    import type {
      CountryOption,
      RESTCountriesV5Response,
      RESTCountryV5,
    } from '../interfaces/country.interface';

    @Service()
    export class CountryService {
      private http = inject(HttpClient);
      private headers = new HttpHeaders({
        Authorization: `Bearer ${environment.restCountriesApiKey}`,
      });

      private _regions = ['Africa', 'Americas', 'Asia', 'Europe', 'Oceania'];

      get regions(): string[] {
        return [...this._regions];
      }

      private mapToOption(item: RESTCountryV5): CountryOption {
        return {
          cca3: item.codes.alpha_3,
          name: item.names.translations?.['spa']?.common ?? item.names.common,
          borders: item.borders ?? [],
        };
      }

      getCountriesByRegion(region: string): Observable<CountryOption[]> {
        if (!region) return of([]);

        const url = `${environment.restCountriesApiUrl}/region/${region}`;
        return this.http
          .get<RESTCountriesV5Response>(url, {
            headers: this.headers,
            params: { limit: 100 },
          })
          .pipe(
            map((resp) => resp.data.objects.map((item) => this.mapToOption(item)))
          );
      }

      getCountryByAlphaCode(alphaCode: string): Observable<CountryOption> {
        const url = `${environment.restCountriesApiUrl}/codes.alpha_3/${alphaCode}`;
        return this.http
          .get<RESTCountriesV5Response>(url, { headers: this.headers })
          .pipe(map((resp) => this.mapToOption(resp.data.objects[0])));
      }

      getCountryNamesByCodeArray(
        countryCodes: string[]
      ): Observable<CountryOption[]> {
        if (!countryCodes || countryCodes.length === 0) return of([]);

        const requests = countryCodes.map((code) =>
          this.getCountryByAlphaCode(code)
        );

        return combineLatest(requests);
      }
    }
    ```

### 4.2. Conectando los 3 `<p-select>` con `effect((onCleanup) => ...)`

=== "country-page.ts"
    ```typescript title="src/app/country/pages/country-page/country-page.ts" hl_lines="18-24 27-35 39-51 55-68"
    import { JsonPipe } from '@angular/common';
    import { Component, effect, inject, signal } from '@angular/core';
    import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
    import { CardModule } from 'primeng/card';
    import { MessageModule } from 'primeng/message';
    import { SelectModule } from 'primeng/select';
    import { TagModule } from 'primeng/tag';
    import { filter, switchMap, tap } from 'rxjs';
    import type { CountryOption } from '../../interfaces/country.interface';
    import { CountryService } from '../../services/country.service';

    @Component({
      selector: 'app-country-page',
      imports: [
        ReactiveFormsModule,
        JsonPipe,
        CardModule,
        SelectModule,
        MessageModule,
        TagModule,
      ],
      templateUrl: './country-page.html',
    })
    export class CountryPage {
      private fb = inject(FormBuilder);
      private countryService = inject(CountryService);

      regions = signal(this.countryService.regions);
      countriesByRegion = signal<CountryOption[]>([]);
      borders = signal<CountryOption[]>([]);
      isLoadingCountries = signal(false);
      isLoadingBorders = signal(false);

      myForm = this.fb.group({
        region: ['', Validators.required],
        country: ['', Validators.required],
        border: ['', Validators.required],
      });

      onFormChanged = effect((onCleanup) => {
        const regionSubscription = this.onRegionChanged();
        const countrySubscription = this.onCountryChanged();

        onCleanup(() => {
          regionSubscription.unsubscribe();
          countrySubscription.unsubscribe();
        });
      });

      onRegionChanged() {
        return this.myForm
          .get('region')!
          .valueChanges.pipe(
            tap(() => this.myForm.get('country')!.setValue('')),
            tap(() => this.myForm.get('border')!.setValue('')),
            tap(() => {
              this.borders.set([]);
              this.countriesByRegion.set([]);
              this.isLoadingCountries.set(!!this.myForm.get('region')?.value);
            }),
            switchMap((region) =>
              this.countryService.getCountriesByRegion(region ?? '')
            )
          )
          .subscribe((countries) => {
            this.countriesByRegion.set(countries);
            this.isLoadingCountries.set(false);
          });
      }

      onCountryChanged() {
        return this.myForm
          .get('country')!
          .valueChanges.pipe(
            tap(() => this.myForm.get('border')!.setValue('')),
            tap(() => this.borders.set([])),
            filter((value) => (value ?? '').length > 0),
            tap(() => this.isLoadingBorders.set(true)),
            switchMap((alphaCode) =>
              this.countryService.getCountryByAlphaCode(alphaCode ?? '')
            ),
            switchMap((country) =>
              this.countryService.getCountryNamesByCodeArray(country.borders)
            )
          )
          .subscribe((borders) => {
            this.borders.set(borders);
            this.isLoadingBorders.set(false);
          });
      }
    }
    ```

=== "country-page.html"
    ```html title="src/app/country/pages/country-page/country-page.html" hl_lines="6-13 19-30 35-45"
    <p-card header="Selectores Anidados" subheader="PrimeNG Select con filtro instantáneo y REST Countries v5">
      <form [formGroup]="myForm" class="form-stack">
        <!-- Selector 1: Continente -->
        <div class="field-block">
          <label style="font-weight: 600;">Continente</label>
          <p-select
            formControlName="region"
            [options]="regions()"
            placeholder="-- Selecciona continente --"
            [showClear]="true"
            [fluid]="true"
          />
        </div>

        <!-- Selector 2: País (con buscador [filter]="true" y [loading]) -->
        @if (countriesByRegion().length > 0 || isLoadingCountries()) {
          <div class="field-block">
            <label style="font-weight: 600;">País</label>
            <p-select
              formControlName="country"
              [options]="countriesByRegion()"
              optionLabel="name"
              optionValue="cca3"
              placeholder="-- Selecciona país --"
              [filter]="true"
              filterBy="name"
              [loading]="isLoadingCountries()"
              [showClear]="true"
              [fluid]="true"
            />
          </div>
        }

        <!-- Selector 3: Fronteras -->
        @if (borders().length > 0 || isLoadingBorders()) {
          <div class="field-block">
            <label style="font-weight: 600;">Fronteras</label>
            <p-select
              formControlName="border"
              [options]="borders()"
              optionLabel="name"
              optionValue="cca3"
              placeholder="-- Selecciona frontera --"
              [filter]="true"
              [loading]="isLoadingBorders()"
              [showClear]="true"
              [fluid]="true"
            />
          </div>
        }
      </form>
    </p-card>

    <div style="margin-top: 1.5rem;">
      <p-card header="Estado de Selectores">
        <div class="debug-tags">
          <p-tag
            [value]="'VALID: ' + myForm.valid"
            [severity]="myForm.valid ? 'success' : 'danger'"
          />
        </div>
        <pre>{{ myForm.value | json }}</pre>
      </p-card>
    </div>
    ```

!!! info "📖 Profundiza en el Manual de Referencia"
    * Repasa `effect((onCleanup) => ...)` en **[Manual 05: Signals (`effect`)](manual/05-signals.md#effect)**.
    * Repasa `HttpClient` y RxJS en **[Manual 10: Cliente HTTP e Interceptores](manual/10-http.md)**.

---

### 📝 Tarea Práctica 3: Aviso visual para países insulares sin fronteras

Si el usuario elige **Japón (`JPN`)** o **Australia (`AUS`)**, `borders()` queda vacío tras terminar la carga (`!isLoadingBorders()`). Añade un `<p-message severity="info" icon="pi pi-info-circle">` informando de que ese país no tiene fronteras terrestres registradas.

??? success "Solución Tarea 3 (desplegar para comprobar)"
    ```html title="src/app/country/pages/country-page/country-page.html (fragmento de fronteras)"
    @if (borders().length > 0 || isLoadingBorders()) {
      <div class="field-block">
        <label style="font-weight: 600;">Fronteras</label>
        <p-select
          formControlName="border"
          [options]="borders()"
          optionLabel="name"
          optionValue="cca3"
          placeholder="-- Selecciona frontera --"
          [filter]="true"
          [loading]="isLoadingBorders()"
          [showClear]="true"
          [fluid]="true"
        />
      </div>
    } @else if (myForm.get('country')?.value) {
      <p-message severity="info" icon="pi pi-info-circle">
        Este país no tiene fronteras terrestres registradas.
      </p-message>
    }
    ```

---

## 5. Checklist y Autoevaluación

- [ ] `SwitchesPage` usa `<p-radiobutton>`, `<p-toggleswitch>` y `<p-checkbox [binary]="true">` con `Validators.requiredTrue`.
- [ ] `RegisterPage` muestra el medidor de `<p-password>`, spinner asíncrono en `<p-iconfield>` cuando `pending === true` y valida contraseñas iguales.
- [ ] `CountryPage` encadena tres `<p-select>` con buscador integrado, limpia suscripciones con `onCleanup` y consulta REST Countries v5 con `combineLatest`.

??? question "Autoevaluación rápida: ¿Por qué es obligatorio poner `[binary]="true"` en `<p-checkbox>` cuando se enlaza a `termAndConditions: false`?"
    Porque por defecto `<p-checkbox>` de PrimeNG está pensado para seleccionar **múltiples opciones dentro de un array** (como una lista de aficiones). Al añadir `[binary]="true"`, le indicamos que representa un único interruptor booleano (`true`/`false`), compatible con `Validators.requiredTrue`.
