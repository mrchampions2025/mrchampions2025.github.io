# Publicar las páginas de Director Video AI en GitHub Pages (gratis)

## 0. Antes de nada
Abre los 3 archivos .html con el Bloc de notas y cambia `TU_CORREO` (aparece 2 veces en cada archivo) por tu correo de contacto. Guárdalos.

## 1. Crear la cuenta y el repositorio
1. Entra en https://github.com y crea una cuenta gratis (o inicia sesión si ya tienes una).
2. Arriba a la derecha pulsa **+ → New repository**.
3. En **Repository name** escribe exactamente: `TUUSUARIO.github.io` (con tu nombre de usuario de GitHub).
4. Márcalo como **Public** y pulsa **Create repository**.

## 2. Subir los archivos
1. En el repositorio recién creado pulsa **uploading an existing file** (o **Add file → Upload files**).
2. Arrastra `index.html`, `privacidad.html` y `condiciones.html`.
3. Pulsa **Commit changes**.
4. Espera 1–2 minutos y abre `https://TUUSUARIO.github.io`: debe verse la página.

## 3. Rellenar la Marca en Google Cloud
En **Google Auth Platform → Marca**:
- **Página principal:** `https://TUUSUARIO.github.io/`
- **Política de privacidad:** `https://TUUSUARIO.github.io/privacidad.html`
- **Condiciones del servicio:** `https://TUUSUARIO.github.io/condiciones.html`
- **Dominios autorizados → Añadir dominio:** `TUUSUARIO.github.io`
- Comprueba también el **correo de asistencia** y el **correo de contacto del desarrollador**.

Guarda, vuelve a **Público** y pulsa **Publicar app → Confirmar**.

## 4. Si Google pide verificar el dominio
Si al guardar Google pide demostrar que el dominio es tuyo:
1. Entra en https://search.google.com/search-console, pulsa **Añadir propiedad → Prefijo de URL** y escribe `https://TUUSUARIO.github.io/`.
2. Elige **Archivo HTML** y descarga el archivo que te da (algo como `google1234abcd.html`).
3. Súbelo al repositorio igual que en el paso 2 y pulsa **Verificar** en Search Console.

Usa en Search Console la misma cuenta de Google que en Google Cloud.
