---
icon: lucide/shield-check
title: 20. TesloShop - Auth JWT, Interceptores y Guards
---

# Sección 20: TesloShop — Autenticación JWT, Interceptores Funcionales y Guards

<div class="badges">
  <span class="badge badge-angular">Angular 22</span>
  <span class="badge badge-signals">AuthService · Signals</span>
  <span class="badge badge-pro">JWT · authInterceptor</span>
  <span class="badge badge-warning">CanMatchFn Guards</span>
</div>

Toda tienda real necesita identificar a sus usuarios, proteger las rutas de acceso según su estado de sesión y adjuntar automáticamente el token de seguridad en las peticiones protegidas. En esta unidad construimos el módulo **`@auth`** con **JSON Web Tokens (JWT)**, persistencia en `localStorage`, validación automática al arrancar (`checkStatusResource`), refactorización *DRY*, interceptores funcionales (`HttpInterceptorFn`) y protección de rutas mediante **`CanMatchFn`**.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `teslo-shop` (módulo `@auth`, *AuthLayout*, *LoginPage*, *RegisterPage*, *AuthService*, *authInterceptor* y *NotAuthenticatedGuard*).
* **Stack Tecnológico (Angular 22):** Formularios reactivos (`FormBuilder`, `Validators`), `@Service()`, `signal()` privado + `computed()` público, `rxResource({ stream })`, `catchError`, `of`, `map`, `firstValueFrom`, `HttpInterceptorFn` + `withInterceptors()`, `CanMatchFn`.
* **Patrones Arquitectónicos:**
  * **Estado reactivo encapsulado (Store en Servicio):** solo `AuthService` puede mutar `_authStatus`, `_user` y `_token`; los componentes únicamente leen propiedades `computed` de solo lectura.
  * **DRY (*Don't Repeat Yourself*):** centralización de éxito y error de sesión en `handleAuthSuccess()` y `handleAuthError()`.
  * **Inyección transversal mediante Interceptores:** ningún servicio de negocio gestiona manualmente cabeceras `Authorization`.
* **Código Fuente Base de Referencia:** [GitHub - DevTalles Angular TesloShop (`fin-seccion-20`)](https://github.com/DevTalles-corp/angular-tesloshop/tree/fin-seccion-20) *(actualizado a Angular 22 y sintaxis moderna)*.

![Flujo de autenticación JWT, AuthService con Signals, authInterceptor y Guards CanMatchFn en TesloShop](assets/images/tesloshop-auth-jwt-flujo.svg)

!!! info "📖 Referencias Oficiales y Manual de Consulta"
    * **Manual de Referencia del Curso:** [10. Interceptores HTTP](manual/10-http.md#seccion-6-interceptors) · [Modelo Cebolla de Interceptores](manual/10-http.md#67-multiples-interceptores-y-orden-de-ejecucion-modelo-cebolla) · [11. Route Guards Funcionales](manual/11-router.md#seccion-2-route-guards-guardias-funcionales-forma-moderna) · [12. Reactive Forms](manual/12-formularios.md#seccion-2-reactive-forms-enfoque-principal)
    * **Guía Oficial de Angular:** [angular.dev · HTTP Interceptors](https://angular.dev/guide/http/interceptors) · [angular.dev · Route Guards](https://angular.dev/guide/routing/common-router-tasks#preventing-unauthorized-access)

---

## 1. Módulo `@auth`: Rutas, `AuthLayout` y `LoginPage`

### 1.1. Estructura del módulo y rutas perezosas

Registramos el prefijo `/auth` dentro de `src/app/app.routes.ts` y definimos sus páginas hijas (`login` y `register`) en `src/app/auth/auth.routes.ts`:

=== "auth.routes.ts"
    ```typescript title="src/app/auth/auth.routes.ts"
    import { Routes } from '@angular/router';
    import { AuthLayout } from './layouts/auth-layout/auth-layout';
    import { LoginPage } from './pages/login-page/login-page';
    import { RegisterPage } from './pages/register-page/register-page';

    export const authRoutes: Routes = [
      {
        path: '',
        component: AuthLayout,
        children: [
          {
            path: 'login',
            component: LoginPage,
          },
          {
            path: 'register',
            component: RegisterPage,
          },
          {
            path: '**',
            redirectTo: 'login',
          },
        ],
      },
    ];

    export default authRoutes;
    ```

=== "app.routes.ts"
    ```typescript title="src/app/app.routes.ts" hl_lines="3 6-9"
    import { Routes } from '@angular/router';
    import { NotAuthenticatedGuard } from '@auth/guards/not-authenticated.guard';

    export const routes: Routes = [
      {
        path: 'auth',
        loadChildren: () => import('./auth/auth.routes'),
        canMatch: [NotAuthenticatedGuard], // (1)!
      },
      {
        path: '',
        loadChildren: () => import('./store-front/store-front.routes'),
      },
    ];
    ```

1. Protegeremos esta ruta con `NotAuthenticatedGuard` en el **Apartado 6** para evitar que un usuario con sesión abierta pueda entrar de nuevo en `/auth/login`.

### 1.2. `AuthLayout` centrado con DaisyUI

Creamos una tarjeta centrada sobre toda la altura de la pantalla para alojar tanto el inicio de sesión como el registro:

=== "auth-layout.ts"
    ```typescript title="src/app/auth/layouts/auth-layout/auth-layout.ts"
    import { Component } from '@angular/core';
    import { RouterOutlet } from '@angular/router';

    @Component({
      selector: 'app-auth-layout',
      imports: [RouterOutlet],
      templateUrl: './auth-layout.html',
    })
    export class AuthLayout {}
    ```

=== "auth-layout.html"
    ```html title="src/app/auth/layouts/auth-layout/auth-layout.html"
    <div class="flex items-center justify-center min-h-screen px-4">
      <div class="w-full max-w-xs bg-base-200 shadow-2xl rounded-xl p-6">
        <h1 class="text-2xl font-montserrat font-bold text-secondary text-center mb-4">
          Autenticación
        </h1>

        <router-outlet />
      </div>
    </div>
    ```

### 1.3. `LoginPage` con Formulario Reactivo

Implementamos un formulario con `FormBuilder` (`email` obligatorio con formato de correo y `password` obligatorio con mínimo 6 caracteres). Si las credenciales fallan o el formulario no es válido, mostramos una alerta DaisyUI durante 2 segundos controlada por la señal `hasError`:

=== "login-page.ts"
    ```typescript title="src/app/auth/pages/login-page/login-page.ts" hl_lines="18-23 28-44"
    import { Component, inject, signal } from '@angular/core';
    import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
    import { Router, RouterLink } from '@angular/router';

    import { AuthService } from '@auth/services/auth.service';

    @Component({
      selector: 'app-login-page',
      imports: [RouterLink, ReactiveFormsModule],
      templateUrl: './login-page.html',
    })
    export class LoginPage {
      fb = inject(FormBuilder);
      hasError = signal(false);

      router = inject(Router);
      authService = inject(AuthService);

      loginForm = this.fb.group({
        email: ['', [Validators.required, Validators.email]],
        password: ['', [Validators.required, Validators.minLength(6)]],
      });

      private triggerErrorAlert() {
        this.hasError.set(true);
        setTimeout(() => this.hasError.set(false), 2000);
      }

      onSubmit() {
        if (this.loginForm.invalid) {
          this.triggerErrorAlert();
          return;
        }

        const { email = '', password = '' } = this.loginForm.value;

        this.authService.login(email!, password!).subscribe((isAuthenticated) => {
          if (isAuthenticated) {
            this.router.navigateByUrl('/'); // (1)!
            return;
          }

          this.triggerErrorAlert();
        });
      }
    }
    ```

=== "login-page.html"
    ```html title="src/app/auth/pages/login-page/login-page.html"
    <form class="flex flex-col gap-3" [formGroup]="loginForm" (ngSubmit)="onSubmit()">
      <label class="input input-bordered flex items-center gap-2 w-full">
        <input
          type="email"
          class="grow"
          placeholder="Correo electrónico"
          formControlName="email"
        />
      </label>

      <label class="input input-bordered flex items-center gap-2 w-full">
        <input
          type="password"
          class="grow"
          placeholder="Contraseña"
          formControlName="password"
        />
      </label>

      <button type="submit" class="btn btn-secondary mt-2">
        Iniciar sesión
      </button>

      <p class="text-slate-400 text-sm text-center mt-2">
        ¿No tienes cuenta?
        <a routerLink="/auth/register" class="text-secondary hover:underline">Crea una aquí</a>
      </p>
    </form>

    @if (hasError()) {
      <div
        role="alert"
        class="alert alert-error animate-fadeIn fixed bottom-5 right-5 w-auto max-w-sm shadow-lg"
      >
        <span>Por favor, revisa el correo electrónico y la contraseña.</span>
      </div>
    }
    ```

1. Tras un inicio de sesión exitoso redirigimos al catálogo principal `/` con `navigateByUrl('/')`.

---

## 2. Anatomía de un JWT y `AuthService` con Signals

### 2.1. ¿Qué contiene un JSON Web Token (JWT)?

Cuando el backend valida un usuario, responde con los datos del perfil (`user`) y una cadena firmada llamada **JWT**, compuesta por tres bloques separados por puntos (`xxxxx.yyyyy.zzzzz`):

1. **Header:** algoritmo de firma (ej. `HS256`) y tipo (`JWT`).
2. **Payload:** datos públicos (*claims*) como el `id` del usuario, fecha de emisión y expiración. ==Nunca guardes contraseñas ni datos sensibles dentro del JWT==, pues está codificado en Base64URL (cualquiera puede leerlo).
3. **Signature:** firma criptográfica generada con el secreto del servidor (`JWT_SECRET`). Si alguien manipula el payload en el navegador, la firma deja de coincidir y el backend rechaza el token con `401 Unauthorized`.

Definimos su contrato TypeScript en `@auth/interfaces/auth-response.interface.ts`:

=== "auth-response.interface.ts"
    ```typescript title="src/app/auth/interfaces/auth-response.interface.ts"
    import { User } from './user.interface';

    export interface AuthResponse {
      user: User;
      token: string;
    }
    ```

### 2.2. Máquina de estados y refactorización *DRY* en `AuthService`

Un error frecuente en aplicaciones SPA es usar un simple booleano `isLoggedIn: boolean`. Durante los milisegundos iniciales al recargar el navegador aún **no sabemos** si el token guardado en `localStorage` sigue siendo válido. Por eso modelamos **tres estados explícitos**: `'checking' | 'authenticated' | 'not-authenticated'`.

Además, aplicamos el principio **DRY (*Don't Repeat Yourself*)**: tanto `login()`, como `register()` y `checkStatus()` hacen exactamente lo mismo cuando responden bien (`handleAuthSuccess`) o cuando fallan (`handleAuthError`).

=== "auth.service.ts"
    ```typescript title="src/app/auth/services/auth.service.ts" hl_lines="1 10-25 27-29 31-42 62-77"
    import { Service, computed, inject, signal } from '@angular/core';
    import { HttpClient } from '@angular/common/http';
    import { rxResource } from '@angular/core/rxjs-interop';
    import { Observable, catchError, map, of } from 'rxjs';

    import { AuthResponse } from '@auth/interfaces/auth-response.interface';
    import { User } from '@auth/interfaces/user.interface';
    import { environment } from 'src/environments/environment';

    type AuthStatus = 'checking' | 'authenticated' | 'not-authenticated';
    const baseUrl = environment.baseUrl;

    @Service()
    export class AuthService {
      private _authStatus = signal<AuthStatus>('checking');
      private _user = signal<User | null>(null);
      private _token = signal<string | null>(localStorage.getItem('token')); // (1)!

      private http = inject(HttpClient);

      checkStatusResource = rxResource({
        stream: () => this.checkStatus(), // (2)!
      });

      // Señales públicas de solo lectura
      authStatus = computed<AuthStatus>(() => {
        if (this._authStatus() === 'checking') return 'checking';
        return this._user() ? 'authenticated' : 'not-authenticated';
      });

      user = computed(() => this._user());
      token = computed(() => this._token());
      isAdmin = computed(() => this._user()?.roles.includes('admin') ?? false); // (3)!

      login(email: string, password: string): Observable<boolean> {
        return this.http
          .post<AuthResponse>(`${baseUrl}/auth/login`, { email, password })
          .pipe(
            map((resp) => this.handleAuthSuccess(resp)),
            catchError((error) => this.handleAuthError(error)),
          );
      }

      register(fullName: string, email: string, password: string): Observable<boolean> {
        return this.http
          .post<AuthResponse>(`${baseUrl}/auth/register`, { fullName, email, password })
          .pipe(
            map((resp) => this.handleAuthSuccess(resp)),
            catchError((error) => this.handleAuthError(error)),
          );
      }

      checkStatus(): Observable<boolean> {
        const token = localStorage.getItem('token');
        if (!token) {
          this.logout();
          return of(false);
        }

        return this.http.get<AuthResponse>(`${baseUrl}/auth/check-status`).pipe(
          map((resp) => this.handleAuthSuccess(resp)),
          catchError((error) => this.handleAuthError(error)),
        );
      }

      logout() {
        this._user.set(null);
        this._token.set(null);
        this._authStatus.set('not-authenticated');
        localStorage.removeItem('token');
      }

      private handleAuthSuccess({ token, user }: AuthResponse): boolean {
        this._user.set(user);
        this._authStatus.set('authenticated');
        this._token.set(token);
        localStorage.setItem('token', token);
        return true;
      }

      private handleAuthError(_error: unknown): Observable<boolean> {
        this.logout();
        return of(false);
      }
    }
    ```

1. Al instanciarse el servicio leemos inmediatamente si hay un `token` guardado en `localStorage` para que `authInterceptor` pueda enviarlo en la llamada de `checkStatus()`.
2. En **Angular 22**, `rxResource` sin parámetros dinámicos se define directamente con `stream: () => this.checkStatus()`, ejecutándose automáticamente en cuanto algún consumidor o el propio servicio inicia la sesión.
3. Dejamos preparada la señal `isAdmin` que utilizaremos en la **Sección 21** para proteger el panel administrativo.

---

## 3. Estado de Sesión en `FrontNavbar`

Conectamos `AuthService` en `FrontNavbar` para adaptar dinámicamente la esquina derecha de la barra superior a los tres posibles estados de sesión (`authenticated`, `not-authenticated` y `checking`):

=== "front-navbar.ts"
    ```typescript title="src/app/store-front/components/front-navbar/front-navbar.ts" hl_lines="1 3 10"
    import { Component, inject } from '@angular/core';
    import { RouterLink, RouterLinkActive } from '@angular/router';
    import { AuthService } from '@auth/services/auth.service';

    @Component({
      selector: 'front-navbar',
      imports: [RouterLink, RouterLinkActive],
      templateUrl: './front-navbar.html',
    })
    export class FrontNavbar {
      authService = inject(AuthService);
    }
    ```

=== "front-navbar.html (bloque navbar-end)"
    ```html title="src/app/store-front/components/front-navbar/front-navbar.html"
    <div class="navbar-end gap-4">
      @if (authService.authStatus() === 'authenticated') {
        <span class="btn btn-ghost pointer-events-none">
          {{ authService.user()?.fullName }}
        </span>
        <button class="btn btn-sm btn-error" (click)="authService.logout()">
          Salir
        </button>
      } @else if (authService.authStatus() === 'not-authenticated') {
        <a routerLink="/auth/login" class="btn btn-secondary">
          Iniciar sesión
        </a>
      } @else {
        <span class="btn btn-ghost btn-sm">Comprobando...</span>
      }
    </div>
    ```

---

## 4. Interceptores Funcionales (`HttpInterceptorFn`)

Si observas `checkStatus()` en `AuthService`, ¡no enviamos manualmente la cabecera `Authorization`! ¿Por qué? Porque en lugar de repetir esa lógica en cada servicio protegido, centralizamos el inyectado del JWT con un **interceptor funcional**.

### 4.1. Ejemplo didáctico: `loggingInterceptor`

Un interceptor es simplemente una función que recibe la petición saliente (`req`) y un manejador `next` para continuar la cadena HTTP (consulta el [Modelo Cebolla en el Manual de Referencia](manual/10-http.md#67-multiples-interceptores-y-orden-de-ejecucion-modelo-cebolla)):

=== "logging.interceptor.ts"
    ```typescript title="src/app/shared/interceptors/logging.interceptor.ts"
    import { HttpEvent, HttpEventType, HttpHandlerFn, HttpRequest } from '@angular/common/http';
    import { Observable, tap } from 'rxjs';

    export function loggingInterceptor(
      req: HttpRequest<unknown>,
      next: HttpHandlerFn,
    ): Observable<HttpEvent<unknown>> {
      return next(req).pipe(
        tap((event) => {
          if (event.type === HttpEventType.Response) {
            console.log(`${req.url} respondió con estado ${event.status}`);
          }
        }),
      );
    }
    ```

### 4.2. Interceptor real: `authInterceptor`

Las peticiones `HttpRequest` en Angular son **inmutables**: nunca modificamos `req` directamente, sino que creamos una copia clonada (`req.clone(...)`) añadiendo la cabecera `Authorization: Bearer <token>`:

=== "auth.interceptor.ts"
    ```typescript title="src/app/auth/interceptors/auth.interceptor.ts" hl_lines="6-12"
    import { HttpHandlerFn, HttpRequest } from '@angular/common/http';
    import { inject } from '@angular/core';
    import { AuthService } from '@auth/services/auth.service';

    export function authInterceptor(req: HttpRequest<unknown>, next: HttpHandlerFn) {
      const token = inject(AuthService).token();

      if (!token) {
        return next(req); // (1)!
      }

      const newReq = req.clone({
        headers: req.headers.append('Authorization', `Bearer ${token}`),
      });

      return next(newReq);
    }
    ```

1. **Mejora sobre el código de referencia:** si `token()` es `null` (usuario anónimo navegando por el catálogo), evitamos enviar una cabecera errónea `Authorization: Bearer null` y dejamos pasar la petición original intacta.

Registramos el interceptor en `src/app/app.config.ts`:

=== "src/app/app.config.ts"
    ```typescript title="src/app/app.config.ts" hl_lines="4 6 12"
    import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
    import { provideRouter } from '@angular/router';
    import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';

    import { authInterceptor } from '@auth/interceptors/auth.interceptor';
    import { routes } from './app.routes';

    export const appConfig: ApplicationConfig = {
      providers: [
        provideBrowserGlobalErrorListeners(),
        provideRouter(routes),
        provideHttpClient(withFetch(), withInterceptors([authInterceptor])),
      ],
    };
    ```

---

## 5. Protección de Rutas con `NotAuthenticatedGuard` (`CanMatchFn`)

Si un usuario ya ha iniciado sesión, **no tiene sentido** permitir que navegue a `/auth/login` o `/auth/register`. Protegemos la ruta padre `auth` con un **Guard funcional `CanMatchFn`**.

!!! info "¿Por qué `CanMatchFn` en lugar de `CanActivateFn`?"
    - **`CanActivateFn`** primero **descarga el código JavaScript (*chunk lazy*)** y evalúa si permite activar el componente.
    - **`CanMatchFn`** decide **antes de descargar el *chunk*** si esa definición de ruta coincide o no. Si devuelve `false`, ni siquiera carga el módulo en memoria y continúa evaluando el resto de rutas.

=== "not-authenticated.guard.ts"
    ```typescript title="src/app/auth/guards/not-authenticated.guard.ts" hl_lines="6-17"
    import { inject } from '@angular/core';
    import { CanMatchFn, Route, Router, UrlSegment } from '@angular/router';
    import { firstValueFrom } from 'rxjs';
    import { AuthService } from '@auth/services/auth.service';

    export const NotAuthenticatedGuard: CanMatchFn = async (
      _route: Route,
      _segments: UrlSegment[],
    ) => {
      const authService = inject(AuthService);
      const router = inject(Router);

      const isAuthenticated = await firstValueFrom(authService.checkStatus()); // (1)!

      if (isAuthenticated) {
        router.navigateByUrl('/');
        return false; // (2)!
      }

      return true;
    };
    ```

1. Convertimos el `Observable<boolean>` de `checkStatus()` en una promesa con `firstValueFrom` para esperar a que termine la verificación real contra el servidor antes de tomar una decisión.
2. Si ya está autenticado, redirigimos a `/` y devolvemos `false` para bloquear el acceso a `/auth/*`.

---

## 🧩 Tarea Práctica Principal: Implementar `RegisterPage`

En el módulo `@auth` ya hemos dejado preparada la ruta `/auth/register` y el método `authService.register(fullName, email, password)`. Tu reto consiste en implementar la pantalla de registro completa:

1. Crea un formulario reactivo en `RegisterPage` con tres campos obligatorios:
   * `fullName`: requerido, mínimo 3 caracteres.
   * `email`: requerido y con formato de correo válido.
   * `password`: requerido, mínimo 6 caracteres.
2. Conecta el envío (`onSubmit`) con `this.authService.register(...)`.
3. Si el registro tiene éxito, redirige a `/`. Si falla (por ejemplo, correo duplicado en el servidor), muestra una alerta de error durante 2 segundos.

??? success "Ver solución propuesta (`register-page.ts` y `register-page.html`)"
    === "register-page.ts"
        ```typescript title="src/app/auth/pages/register-page/register-page.ts"
        import { Component, inject, signal } from '@angular/core';
        import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
        import { Router, RouterLink } from '@angular/router';
        import { AuthService } from '@auth/services/auth.service';

        @Component({
          selector: 'app-register-page',
          imports: [RouterLink, ReactiveFormsModule],
          templateUrl: './register-page.html',
        })
        export class RegisterPage {
          fb = inject(FormBuilder);
          router = inject(Router);
          authService = inject(AuthService);

          hasError = signal(false);

          registerForm = this.fb.group({
            fullName: ['', [Validators.required, Validators.minLength(3)]],
            email: ['', [Validators.required, Validators.email]],
            password: ['', [Validators.required, Validators.minLength(6)]],
          });

          private triggerErrorAlert() {
            this.hasError.set(true);
            setTimeout(() => this.hasError.set(false), 2000);
          }

          onSubmit() {
            if (this.registerForm.invalid) {
              this.triggerErrorAlert();
              return;
            }

            const { fullName = '', email = '', password = '' } = this.registerForm.value;

            this.authService
              .register(fullName!, email!, password!)
              .subscribe((isRegistered) => {
                if (isRegistered) {
                  this.router.navigateByUrl('/');
                  return;
                }

                this.triggerErrorAlert();
              });
          }
        }
        ```

    === "register-page.html"
        ```html title="src/app/auth/pages/register-page/register-page.html"
        <form class="flex flex-col gap-3" [formGroup]="registerForm" (ngSubmit)="onSubmit()">
          <label class="input input-bordered flex items-center gap-2 w-full">
            <input
              type="text"
              class="grow"
              placeholder="Nombre completo"
              formControlName="fullName"
            />
          </label>

          <label class="input input-bordered flex items-center gap-2 w-full">
            <input
              type="email"
              class="grow"
              placeholder="Correo electrónico"
              formControlName="email"
            />
          </label>

          <label class="input input-bordered flex items-center gap-2 w-full">
            <input
              type="password"
              class="grow"
              placeholder="Contraseña (mín. 6)"
              formControlName="password"
            />
          </label>

          <button type="submit" class="btn btn-secondary mt-2">
            Crear cuenta
          </button>

          <p class="text-slate-400 text-sm text-center mt-2">
            ¿Ya tienes cuenta?
            <a routerLink="/auth/login" class="text-secondary hover:underline">Inicia sesión</a>
          </p>
        </form>

        @if (hasError()) {
          <div
            role="alert"
            class="alert alert-error animate-fadeIn fixed bottom-5 right-5 w-auto max-w-sm shadow-lg"
          >
            <span>No se pudo completar el registro. Revisa los datos introducidos.</span>
          </div>
        }
        ```

---

## 📝 Autoevaluación rápida

??? question "1. ¿Por qué `AuthService` define señales privadas (`_user`, `_token`, `_authStatus`) y expone propiedades `computed` públicas en lugar de dejar las señales públicas directamente?"
    Para garantizar el **encapsulamiento**: ningún componente externo puede hacer `.set()` sobre el usuario o el token por error; todas las transiciones de sesión pasan obligatoriamente por los métodos del servicio (`login`, `register`, `checkStatus`, `logout`).

??? question "2. ¿Por qué hay que llamar a `req.clone(...)` dentro de `authInterceptor`?"
    Porque las instancias de `HttpRequest` son inmutables en Angular. Modificar directamente sus cabeceras provocaría errores en reintentos o trazabilidad; `req.clone()` crea una copia limpia con la cabecera `Authorization` añadida.

??? question "3. Si el JWT expira o se borra manualmente de `localStorage`, ¿qué ocurre al recargar la página?"
    `checkStatusResource` ejecuta `checkStatus()`, la petición o comprobación local falla, `handleAuthError` invoca a `logout()`, elimina cualquier resto en `localStorage` y sitúa `_authStatus` en `'not-authenticated'`.
