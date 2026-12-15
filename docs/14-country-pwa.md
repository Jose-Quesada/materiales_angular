---
icon: lucide/smartphone
title: 14. CountryApp - PWA Instalable
---

# Sección 14: CountryApp — Convertir la Aplicación en PWA Instalable (Móvil y PC)

Hasta ahora, **CountryApp** se ejecuta como una aplicación web convencional dentro de una pestaña del navegador. ¿Cómo podemos hacer que el usuario pueda **instalarla como aplicación independiente** en el escritorio de su PC (Windows, macOS, Linux) y en la pantalla de inicio de su móvil (Android e iOS), con su propio icono y capacidad de funcionar **sin conexión (*offline*)**, sin reescribir ni una línea de la lógica de Angular?

La respuesta es convertirla en una **PWA (*Progressive Web App*)** mediante el paquete oficial **`@angular/pwa`**.

---

## 📋 Ficha Técnica y Objetivos Didácticos

* **Proyecto:** `country-app` (Empaquetado instalable multiplataforma y caché *offline*).
* **Herramientas (Angular 22):** `@angular/pwa`, `manifest.webmanifest`, `ngsw-config.json`, `provideServiceWorker()`, `SwUpdate`, servidor estático local (`http-server`).
* **Objetivos de aprendizaje:**
  1. Comprender los tres pilares técnicos de una PWA: **HTTPS / `localhost`**, **Web App Manifest** y **Service Worker**.
  2. Instalar y analizar todo lo que genera `ng add @angular/pwa` en Angular 22.
  3. Personalizar el manifiesto (`manifest.webmanifest`) y configurar estrategias de caché para el *App Shell* y la API externa (`dataGroups` en `ngsw-config.json`).
  4. Probar la instalación y el modo *offline* mediante compilación de producción (`ng build`), entendiendo por qué `ng serve` no activa el *Service Worker*.
  5. Detectar nuevas versiones desplegadas usando **`SwUpdate`** para invitar al usuario a actualizar la app.

``` mermaid
flowchart TD
    User["<b>Usuario (PC / Android / iOS)</b><br/>Instala CountryApp desde el navegador"] --> SW{"<b>Service Worker</b><br/><code>ngsw-worker.js</code>"}
    SW -- "1. App Shell (HTML, JS, CSS)" --> CacheApp["<b>assetGroups (prefetch)</b><br/>Arranque instantáneo sin red"]
    SW -- "2. Peticiones REST Countries v5" --> CacheAPI["<b>dataGroups (freshness)</b><br/>Red primero; si falla, caché local"]
    CacheAPI -. "Si hay conexión" .-> API["<b>REST Countries API v5</b>"]
```

---

## 1. Los Tres Pilares de una PWA

Para que un navegador (Chrome, Edge, Safari) reconozca una web Angular como **aplicación instalable**, deben cumplirse tres requisitos:

1. **Contexto seguro (HTTPS o `localhost`):** los *Service Workers* interceptan tráfico de red, por lo que los navegadores exigen HTTPS en producción (GitHub Pages, Vercel, Netlify ya lo incluyen gratis) o `localhost` durante pruebas locales.
2. **Manifiesto Web (`manifest.webmanifest`):** archivo JSON que describe el nombre de la app, iconos, colores de tema y modo de visualización (`"display": "standalone"` para ocultarle la barra de direcciones del navegador al abrirla instalada).
3. **Service Worker (`ngsw-worker.js`):** *script* en segundo plano separado del hilo principal que cachea los archivos de la aplicación y gestiona las peticiones de red según las reglas de `ngsw-config.json`.

---

## 2. Instalación Automática con `@angular/pwa`

En la raíz de `country-app`, ejecutamos el *schematic* oficial de Angular CLI:

```bash
ng add @angular/pwa
```

Este único comando realiza **5 cambios automáticos** en tu proyecto:

| Archivo creado / modificado | Qué aporta a `CountryApp` |
| :--- | :--- |
| `public/manifest.webmanifest` | Metadatos de instalación (nombre, `theme_color`, `display: "standalone"`, lista de iconos). |
| `public/icons/icon-*.png` | Juego completo de iconos desde `72x72` hasta `512x512` listos para PC, Android e iOS. |
| `ngsw-config.json` | Reglas de caché de archivos estáticos (`assetGroups`) y datos de red (`dataGroups`). |
| `src/index.html` | Añade `<link rel="manifest" href="manifest.webmanifest">` y `<meta name="theme-color">`. |
| `src/app/app.config.ts` | Registra `provideServiceWorker('ngsw-worker.js', { enabled: !isDevMode(), ... })`. |

!!! note "¿Por qué pone `enabled: !isDevMode()` en `app.config.ts`?"
    Durante el desarrollo diario (`ng serve`), quieres ver tus cambios de código al instante sin que un *Service Worker* sirva archivos viejos desde caché. Por eso Angular solo activa `ngsw-worker.js` en compilaciones de producción (`ng build`).

---

### 📝 Tarea 1: Personalizar `manifest.webmanifest` para `CountryApp`

Abre `public/manifest.webmanifest` y personalízalo para que al instalar la app en PC o móvil aparezca con identidad propia:

1. Establece `"name": "CountryApp — Explorador de Países"` y `"short_name": "CountryApp"`.
2. Configura `"theme_color": "#1976d2"` (o el color principal de tu tema DaisyUI) y `"background_color": "#0f172a"`.
3. Asegúrate de que `"display": "standalone"`, `"scope": "./"` y `"start_url": "./"` están configurados correctamente.

??? success "Solución Tarea 1 (desplegar para comprobar)"
    ```json title="public/manifest.webmanifest"
    {
      "name": "CountryApp — Explorador de Países",
      "short_name": "CountryApp",
      "theme_color": "#1976d2",
      "background_color": "#0f172a",
      "display": "standalone",
      "scope": "./",
      "start_url": "./",
      "icons": [
        { "src": "icons/icon-72x72.png", "sizes": "72x72", "type": "image/png", "purpose": "maskable any" },
        { "src": "icons/icon-96x96.png", "sizes": "96x96", "type": "image/png", "purpose": "maskable any" },
        { "src": "icons/icon-128x128.png", "sizes": "128x128", "type": "image/png", "purpose": "maskable any" },
        { "src": "icons/icon-144x144.png", "sizes": "144x144", "type": "image/png", "purpose": "maskable any" },
        { "src": "icons/icon-152x152.png", "sizes": "152x152", "type": "image/png", "purpose": "maskable any" },
        { "src": "icons/icon-192x192.png", "sizes": "192x192", "type": "image/png", "purpose": "maskable any" },
        { "src": "icons/icon-384x384.png", "sizes": "384x384", "type": "image/png", "purpose": "maskable any" },
        { "src": "icons/icon-512x512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable any" }
      ]
    }
    ```

---

## 3. Estrategias de Caché en `ngsw-config.json`

Por defecto, `ngsw-config.json` solo cachea los archivos de tu aplicación (`assetGroups`):
* **`app` (`installMode: "prefetch"`):** descarga `index.html`, JS y CSS en segundo plano nada más instalar la PWA para que siempre arranque sin internet.
* **`assets` (`installMode: "lazy"`):** guarda imágenes, fuentes o iconos conforme el usuario los va viendo.

Pero en **CountryApp** también consultamos la API de **REST Countries v5**. Si queremos que las búsquedas ya consultadas sigan funcionando aunque el usuario pierda la cobertura en el móvil, añadimos un bloque **`dataGroups`** con una de estas dos estrategias:

| Estrategia | Cómo funciona | Cuándo usarla |
| :--- | :--- | :--- |
| **`freshness`** | Intenta ir **primero a la red** (hasta un `timeout`). Si no hay red o tarda demasiado, devuelve la copia en caché. | Datos que cambian con el tiempo o APIs públicas de consulta (ideal para REST Countries). |
| **`performance`** | Devuelve **primero la caché** al instante y solo consulta la red cuando caduca `maxAge`. | Catálogos prácticamente estáticos que rara vez cambian. |

---

### 📝 Tarea 2: Cachear respuestas de REST Countries v5 en `ngsw-config.json`

Añade un bloque `"dataGroups"` al final de `ngsw-config.json` que cachee todas las URLs de `https://api.restcountries.com/countries/v5/**` con:
* `name`: `"rest-countries-api"`
* `strategy`: `"freshness"`
* `maxSize`: `50` (máximo 50 respuestas en caché)
* `maxAge`: `"1d"` (caducidad de 1 día)
* `timeout`: `"5s"` (si la red tarda más de 5 segundos, responde desde caché)

??? success "Solución Tarea 2 (desplegar para comprobar)"
    ```json title="ngsw-config.json (añadir dataGroups)" hl_lines="25-37"
    {
      "$schema": "./node_modules/@angular/service-worker/config/schema.json",
      "index": "/index.html",
      "assetGroups": [
        {
          "name": "app",
          "installMode": "prefetch",
          "resources": {
            "files": [
              "/favicon.ico",
              "/index.csr.html",
              "/index.html",
              "/manifest.webmanifest",
              "/*.css",
              "/*.js"
            ]
          }
        },
        {
          "name": "assets",
          "installMode": "lazy",
          "updateMode": "prefetch",
          "resources": {
            "files": [
              "/**/*.(svg|cur|jpg|jpeg|png|apng|webp|avif|gif|otf|ttf|woff|woff2)"
            ]
          }
        }
      ],
      "dataGroups": [
        {
          "name": "rest-countries-api",
          "urls": [
            "https://api.restcountries.com/countries/v5/**"
          ],
          "cacheConfig": {
            "strategy": "freshness",
            "maxSize": 50,
            "maxAge": "1d",
            "timeout": "5s"
          }
        }
      ]
    }
    ```

---

## 4. Compilar, Probar en Local e Instalar en PC y Móvil

!!! warning "⚠️ Error típico en clase: intentar probar la PWA con `ng serve`"
    Si ejecutas `ng serve`, el Service Worker está desactivado (`!isDevMode()`), por lo que **no aparecerá** el botón de instalar ni funcionará el modo *offline*. Para probar una PWA siempre hay que **compilar en producción** y levantar un servidor estático sobre la carpeta `dist/`.

### Paso 1: Compilar y servir la carpeta `dist/`

```bash
# 1. Compila en modo producción (genera ngsw.json y ngsw-worker.js)
ng build

# 2. Sirve la carpeta generada en http://127.0.0.1:8080 (sin caché HTTP agresiva)
npx http-server -p 8080 -c-1 dist/country-app/browser
```

*(Nota: si tu proyecto en `angular.json` tiene otro `outputPath`, comprueba la ruta exacta dentro de `dist/`).*

### Paso 2: Instalar en PC y en Móvil

* **En PC (Chrome / Edge):** abre `http://127.0.0.1:8080`. A la derecha de la barra de direcciones aparecerá el icono de **Instalar CountryApp** (un monitor con una flecha o un `+`). Al pulsar **Instalar**, la app se abrirá en su propia ventana independiente y aparecerá en el menú Inicio / Aplicaciones de tu sistema operativo.
* **En Android (Chrome):** al desplegar la app en GitHub Pages o Vercel (HTTPS), Chrome mostrará automáticamente el banner *"Añadir CountryApp a la pantalla de inicio"* o podrás instalarla desde el menú `⋮` → **Instalar aplicación**.
* **En iPhone / iPad (Safari):** pulsa el botón **Compartir** (cuadrado con flecha hacia arriba) → **Añadir a la pantalla de inicio**.

---

### 📝 Tarea 3: Verificar el modo *Offline* en DevTools

1. Ejecuta `ng build` y levanta el servidor estático con `npx http-server -p 8080 -c-1 dist/country-app/browser`.
2. Abre `http://127.0.0.1:8080`, realiza una búsqueda por capital (por ejemplo `"Madrid"`).
3. Abre las herramientas de desarrollo (**F12**) → pestaña **Application**:
   * En **Manifest**, comprueba que aparecen el nombre `"CountryApp — Explorador de Países"` y los iconos sin advertencias.
   * En **Service Workers**, comprueba que `ngsw-worker.js` figura como **`activated and is running`**.
   * Marca la casilla **Offline** (en *Service Workers* o en la pestaña *Network*), recarga la página (**F5**) y vuelve a buscar `"Madrid"`.

??? success "Solución Tarea 3 (resultado esperado)"
    * Al recargar con **Offline** marcado, la aplicación **no muestra el dinosaurio de sin conexión**, sino que carga instantáneamente desde el `assetGroup` **`app`**.
    * Al buscar `"Madrid"` de nuevo sin conexión, el `dataGroup` **`rest-countries-api`** detecta que la red falla y devuelve la respuesta guardada en caché (puedes comprobarlo en *Application → Cache Storage*).

---

## 5. Aviso de Nueva Versión con `SwUpdate` (Opcional)

Cuando subes una versión nueva de `CountryApp` a producción, el *Service Worker* descarga los nuevos archivos en segundo plano sin interrumpir al usuario. Podemos inyectar **`SwUpdate`** (de `@angular/service-worker`) en el componente raíz `App` para avisar cuando la actualización está lista.

---

### 📝 Tarea 4: Notificar actualizaciones pendientes en `App`

En `src/app/app.ts` y `src/app/app.html`:

1. Inyecta `SwUpdate` y crea una señal `updateAvailable = signal(false)`.
2. En el constructor (o `ngOnInit`), si `swUpdate.isEnabled` es `true`, suscríbete a `swUpdate.versionUpdates` filtrando `event.type === 'VERSION_READY'` para activar `this.updateAvailable.set(true)`.
3. En `app.html`, si `updateAvailable()` es `true`, muestra un aviso flotante DaisyUI (`toast`) con un botón **«Actualizar ahora»** que recargue la página.

??? success "Solución Tarea 4 (desplegar para comprobar)"
    ```typescript title="src/app/app.ts"
    import { Component, inject, signal } from '@angular/core';
    import { RouterOutlet } from '@angular/router';
    import { SwUpdate } from '@angular/service-worker';
    import { filter } from 'rxjs';
    import { Footer } from './shared/components/footer/footer';

    @Component({
      selector: 'app-root',
      imports: [RouterOutlet, Footer],
      templateUrl: './app.html',
    })
    export class App {
      private swUpdate = inject(SwUpdate);
      updateAvailable = signal(false);

      constructor() {
        if (this.swUpdate.isEnabled) {
          this.swUpdate.versionUpdates
            .pipe(filter((event) => event.type === 'VERSION_READY'))
            .subscribe(() => this.updateAvailable.set(true));
        }
      }

      reloadApp(): void {
        document.location.reload();
      }
    }
    ```

    ```html title="src/app/app.html"
    <main class="m-auto flex-grow flex flex-col min-h-screen">
      <router-outlet />
      <div class="flex-1 flex-grow"></div>
      <app-footer />
    </main>

    @if (updateAvailable()) {
      <div class="toast toast-end">
        <div class="alert alert-info shadow-lg">
          <span>Hay una nueva versión de CountryApp disponible.</span>
          <button class="btn btn-sm btn-primary" (click)="reloadApp()">
            Actualizar ahora
          </button>
        </div>
      </div>
    }
    ```

---

## 6. Checklist Final de PWA

- [ ] `@angular/pwa` instalado y `manifest.webmanifest` personalizado con nombre, colores e iconos.
- [ ] `ngsw-config.json` incluye el `dataGroup` con estrategia `freshness` para REST Countries v5.
- [ ] Comprobada la compilación con `ng build` y servidor estático (`http-server`).
- [ ] Verificado en DevTools → *Application* que `ngsw-worker.js` está activo y la app arranca en modo **Offline**.
- [ ] Probada la instalación como app independiente en PC o móvil.
