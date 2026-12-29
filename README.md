<p align="center">
  <img src="https://raw.githubusercontent.com/AndyCG03/andy_clemente_portfolio/main/public/projects/card-piscina.webp" alt="Piscina La Elisa" width="100%">
</p>

<h1 align="center">Piscina La Elisa</h1>

<p align="center">Sitio con precios, galería y calendario de disponibilidad</p>

Sitio de la Piscina La Elisa, en Boyeros, La Habana. Muestra precios, servicios, galería, disponibilidad y ubicación, y permite escribir por WhatsApp. Incluye un panel para administrar el contenido.

**Stack:** Node.js 18 o superior, Express, JavaScript sin framework y archivos JSON para guardar los datos.

## Qué incluye

- Precios y servicios editables desde el panel.
- Galería con visor, orden y portada; las fotos se optimizan al subirlas.
- Calendario de disponibilidad con reservas y bloqueos.
- Mapa y contacto directo por WhatsApp.
- Diseño adaptable, pensado primero para el móvil.

## Ejecutar

```bash
git clone https://github.com/AndyCG03/piscina_elisa.git
cd piscina_elisa
npm install
cp .env.example .env    # define las credenciales del panel
npm run dev             # http://localhost:3000
```

El panel está en `/admin`. Su uso se explica en [BACKOFFICE.md](BACKOFFICE.md).

## Estructura

```
piscina_elisa/
├── server.js             # API y archivos estáticos
├── config.js             # Puerto, credenciales y secreto
├── lib/
│   ├── store.js          # Lectura y escritura de los JSON
│   ├── auth.js           # Sesión del panel (JWT)
│   └── images.js         # Subida y optimización de imágenes
└── public/
    ├── admin.html        # Panel de administración
    ├── css/
    ├── js/               # Sitio, panel y calendario
    └── images/gallery/   # Fotos
```

## Publicar

Necesita un servidor con Node.js. Con PM2:

```bash
npm install -g pm2
pm2 start server.js --name piscina-elisa
```

Al cambiar `styles.css` o `app.js`, sube el número de versión del enlace (`?v=`) para renovar la caché del navegador.

## Licencia

© 2026 Piscina La Elisa. Todos los derechos reservados.

---

<p align="center">
  <sub>Desarrollado por <a href="https://andyclemente.com"><b>Andy Clemente Gago</b></a><br>
  <a href="https://andyclemente.com">andyclemente.com</a> · <a href="https://github.com/AndyCG03">GitHub</a> · <a href="https://www.linkedin.com/in/andy-clemente-gago/">LinkedIn</a></sub>
</p>
