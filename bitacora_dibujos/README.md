# Trazo · Bitácora de dibujo

Aplicación web personal para organizar proyectos de dibujo. Está hecha con HTML, CSS y JavaScript puro, sin servidor ni instalación de dependencias. La interfaz usa una estética de cuaderno vintage intervenido: papel texturizado, tinta negra, detalles bordó, estrellas y tipografía manuscrita.

## Cómo usarla

1. Abrí `index.html` con Chrome, Edge o Firefox.
2. Elegí **Nuevo dibujo** para crear una ficha.
3. Completá los datos que necesites: estado, fechas, materiales, técnicas, soporte, dimensiones, tonos, imágenes y notas.
4. Abrí cualquier tarjeta para consultar su ficha, editarla, eliminarla o agregar fotos del proceso.
5. Usá **Exportar copia** para descargar un archivo JSON con tus proyectos e imágenes. Guardalo en otro lugar como respaldo.
6. En otro navegador o dispositivo, abrí Trazo y usá el botón de importar (ícono de flecha hacia arriba) para cargar esa copia.

## Publicar en GitHub Pages

1. Creá un repositorio en GitHub.
2. Subí **todos los archivos y carpetas** de esta carpeta a la raíz del repositorio. No quites `paper-texture.jpg`, los iconos, el manifiesto ni `sw.js`, porque forman parte del diseño y del modo instalable.
3. Entrá en **Settings → Pages**.
4. En **Build and deployment**, elegí **Deploy from a branch**.
5. Seleccioná la rama `main` y la carpeta `/ (root)`, y guardá.
6. GitHub te mostrará la dirección pública de la aplicación.

## Cómo se guardan los datos

- Los proyectos y las imágenes se guardan en IndexedDB, dentro del navegador y dispositivo donde usás la app.
- No se envían a un servidor. GitHub Pages publica los archivos de la aplicación, pero no sincroniza los datos entre dispositivos.
- Para pasar tus datos a otro dispositivo, exportá una copia JSON e importala allí.
- Borrar los datos del sitio/navegador puede borrar la bitácora local. Conservá copias de seguridad periódicas.

## Funciones incluidas

- Crear, consultar, editar y eliminar fichas de dibujos.
- Guardar varias imágenes de referencia y fotos del proceso/resultado.
- Registrar fechas de inicio, finalización y objetivo.
- Estados: por empezar, en proceso, en pausa y terminado.
- Porcentaje de avance y horas dedicadas.
- Materiales, técnicas, soporte, dimensiones, tonos y notas.
- Categorías, búsqueda, filtros, orden y favoritos.
- Vista de tarjetas y vista de lista.
- Exportación e importación de copias completas con imágenes.

## Nota

Las imágenes se redimensionan al agregarlas para reducir el espacio ocupado. Aun así, muchas imágenes de gran tamaño pueden consumir bastante almacenamiento del navegador. Exportá copias periódicamente.

## Instalarla en el celular

La app incluye un modo PWA básico:

1. Publicala primero en GitHub Pages (necesita HTTPS para instalarse y activar el modo sin conexión).
2. Abrí el enlace de GitHub Pages desde el navegador del celular.
3. En el menú del navegador, elegí **Agregar a pantalla de inicio** o **Instalar aplicación** (el texto depende del dispositivo).
4. Después de la primera carga, la interfaz puede abrirse sin conexión. Los datos siguen siendo locales a ese navegador/dispositivo.


### Fondo ilustrado

La capa decorativa `sketch-overlay.webp` contiene los nuevos bocetos de fondo. Debe permanecer en la misma carpeta que `index.html`; también está incluida en la caché para el uso sin conexión.
