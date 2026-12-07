# Baby Control

Aplicación web progresiva, mobile-first y en español para registrar alimentación, sueño, cambios de pañal y notas. Los datos se guardan localmente en el navegador mediante `localStorage`; no requiere cuentas, servidor ni compilación.

## Publicar en GitHub Pages
1. Descargá y descomprimí `baby-control-github.zip`.
2. Subí **todo el contenido de la carpeta `baby-control/`** a tu repositorio. `index.html` debe quedar en la raíz principal del repositorio (no dentro de una carpeta adicional).
3. En GitHub, abrí **Settings → Pages → Build and deployment**.
4. En **Source**, elegí **Deploy from a branch**; seleccioná la rama `main` y la carpeta `/(root)`, y guardá.
5. Esperá la publicación y abrí la URL que GitHub Pages indique.

## Agregar al celular
- **iPhone:** abrí el enlace desde Safari, tocá Compartir y elegí **Agregar a pantalla de inicio**.
- **Android:** abrí el enlace en el navegador y usá **Instalar aplicación** o **Agregar a pantalla de inicio**, si aparece.

La aplicación incluye manifest, íconos y service worker para cachear los recursos esenciales. El service worker requiere HTTPS (GitHub Pages lo ofrece); al abrir `index.html` directamente desde el sistema de archivos, la app funciona pero el modo sin conexión y el service worker no están disponibles.

## Datos y privacidad
Los registros permanecen en el almacenamiento local del navegador y dispositivo. Si borrás los datos del navegador o cambiás de dispositivo, podrían perderse. No se sincronizan ni se envían a un servidor. Baby Control es una herramienta de organización y registro. No brinda diagnósticos ni reemplaza la consulta con profesionales de la salud.
