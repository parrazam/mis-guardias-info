# Web de Mis Guardias

Página de presentación y política de privacidad de la app Mis Guardias para Android.

- `index.html`: presentación.
- `privacy.html`: política de privacidad. Es la dirección que piden Google Play y los ajustes de la app: no la muevas.
- `styles.css`, `fonts/` e `img/`: diseño, tipografías (licencia OFL) y capturas con datos inventados.

HTML y CSS sin dependencias. Para verla en local:

```bash
python3 -m http.server 8000
```

Se publica en https://mis-guardias.cuzo.dev/ con GitHub Pages, desde la rama `main`, carpeta raíz.

El dominio pasa por Cloudflare, que oculta los correos: los comentarios `email_off` del HTML lo evitan. No los quites, porque el contacto tiene que leerse sin JavaScript.

Cloudflare guarda los estilos y las imágenes 4 horas. Al cambiar `styles.css`, sube el número de `styles.css?v=2` en los dos HTML.
