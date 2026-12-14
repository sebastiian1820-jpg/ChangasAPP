# AlToque - Prototipo Móvil (GitHub Pages + APK)

Este repositorio contiene la versión de prueba móvil de **AlToque** (sin validación de identidad, con creación rápida de usuarios, modos **Contratar** y **Trabajar**, cálculo automático de comisiones **+5% / -12%**, cuenta neutra y doble confirmación de cierre).

## Paso 1: Subir a GitHub y activar GitHub Pages
1. Creá un repositorio nuevo en GitHub (por ejemplo: `altoque-app`) en modo **Public**.
2. Subí los 4 archivos de esta carpeta (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) a la raíz del repositorio.
3. Andá a **Settings → Pages**.
4. En **Build and deployment → Source**, elegí **Deploy from a branch**.
5. Seleccioná la rama `main` y la carpeta `/ (root)`, y tocá **Save**.
6. Esperá 1–2 minutos y GitHub te dará tu enlace público (ejemplo: `https://tu-usuario.github.io/altoque-app/`).

## Paso 2: Probarla ya en tu celular o generar el `.apk`
- **Opción rápida (sin compilar):** Abrí el enlace de GitHub Pages en **Chrome** desde tu celular → tocá **⋮ → Agregar a la pantalla de inicio / Instalar app**.
- **Opción archivo `.apk` instalable:**
  1. Entrá a [PWABuilder.com](https://www.pwabuilder.com/).
  2. Pegá la URL de tu GitHub Pages (`https://tu-usuario.github.io/altoque-app/`).
  3. Tocá **Package for stores → Android → Generate Package** y descargá el `.apk` para instalarlo en tu teléfono.
