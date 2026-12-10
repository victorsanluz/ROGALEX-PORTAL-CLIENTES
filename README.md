# Rogalex Abogados · Portal del cliente (demo)

Prototipo navegable del portal del cliente del despacho Rogalex Abogados.

> **Aviso:** es una demostración. Todos los datos (clientes, expedientes, documentos) son ficticios y no hay conexión con ningún sistema real.

## Contenido

- `index.html`: el portal completo (estilos y scripts incluidos).
- `logo-rogalex.png`: logotipo del despacho.
- `qrcode.min.js`: librería para generar códigos QR (licencia en `qrcode-LICENSE.txt`).
- `_headers`: cabeceras de seguridad y `noindex` para Netlify / Cloudflare Pages.
- `robots.txt`: evita que los buscadores indexen la demo.

## Ver en local

Abre `index.html` en el navegador, o sirve la carpeta con un servidor estático:

```bash
python3 -m http.server 8000
```

y entra en http://localhost:8000.
