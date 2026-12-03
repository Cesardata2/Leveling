# Leveling — app instalable en el celular

Contenido de esta carpeta (súbelo tal cual, sin carpetas intermedias):

- index.html ......... la app completa, con las fuentes ya incrustadas (funciona sin internet)
- manifest.webmanifest  nombre, color e iconos para que el celular la instale como app
- sw.js .............. service worker: guarda la app para que abra sin conexión
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png

## Publicarla en GitHub Pages

1. Crea un repositorio nuevo, por ejemplo `leveling`.
2. Sube los 7 archivos a la raíz del repositorio (no dentro de una carpeta).
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, carpeta `/ (root)` → Save.
4. Espera 1-2 minutos. Tu URL será `https://TUUSUARIO.github.io/leveling/`.

Importante: el código queda público, pero tus datos no. Todo tu progreso se guarda
solo en el navegador de tu celular, nunca se sube a ningún servidor.

## Instalarla en el celular

Android (Chrome): abre la URL → menú de tres puntos → "Instalar aplicación" o
"Añadir a pantalla de inicio" → Instalar.

iPhone (tiene que ser Safari, no Chrome): abre la URL → botón Compartir →
"Añadir a pantalla de inicio" → Añadir.

Queda con su icono propio, abre a pantalla completa sin barra de navegador y
funciona sin internet.

## Pasar tu progreso actual

Tus puntos, racha y objetivos de la versión que usas hoy no viajan solos:
están guardados en el navegador bajo la dirección de Claude.

1. En la versión actual: Ajustes → Respaldo → copia todo el texto del recuadro.
2. Abre la app ya instalada en el celular → Ajustes → Restaurar → pega el texto.

Hazlo una sola vez, el mismo día, para no perder un día de racha.

## Actualizaciones

Cuando cambies `index.html` en GitHub, la app toma la versión nueva la siguiente
vez que la abras con internet. Si no ves el cambio, ciérrala del todo y vuelve a abrirla.

## Qué NO hace todavía

Los recordatorios suenan solo mientras la app está abierta. Una app instalada
desde la web no puede programar alarmas en segundo plano. Para que te avise con
la app cerrada hay que empaquetarla como APK de Android (Capacitor) o usar las
alarmas del propio celular en paralelo.
