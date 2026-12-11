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

## AutoFirma (firma y acceso con certificado)

En la demo AutoFirma está **simulado**. Para el portal real:

1. **Navegador (sin servidor):** cargar `autoscript.js` (distribuido por el Gobierno de España con el cliente @firma), llamar a `AutoScript.cargarAppAfirma()` y, al pulsar "Firmar con AutoFirma", a `AutoScript.sign(pdfBase64, 'SHA256withRSA', 'PAdES', params, ok, error)`. El hueco ya está preparado en la función `afirmaSign()` de `index.html`. Si el sitio usa CSP, añadir `afirma://*`.
2. **Servidor (necesario):**
   - Servicios intermedios `afirma-signature-storage` y `afirma-signature-retriever` en el mismo dominio (`AutoScript.setServlets(...)`). Son obligatorios para Android e iOS (app AutoFirma) y para navegadores sin conexión local.
   - Backend que entregue el PDF, reciba el PDF firmado, **valide la firma y el certificado** (caducidad y revocación) y lo guarde junto al expediente con registro de auditoría.
   - Para el **acceso** con AutoFirma: el servidor genera un reto de un solo uso, el cliente lo firma y el servidor verifica la firma y que el NIF del certificado coincide con el de la ficha.
3. Cloudflare Pages solo sirve archivos estáticos: los puntos del apartado 2 necesitan un servidor Java (los servicios intermedios son aplicaciones WAR) o el proveedor del portal.
