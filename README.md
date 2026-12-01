# mgc-graph

Wrapper interno de Microsoft Graph API para los proyectos de MGC México.

Incluye:

- **`GraphAuth`**: autenticación OAuth2 (client credentials) contra Azure AD, con caché y renovación automática del token.
- **`GraphClient`**: cliente HTTP genérico contra Microsoft Graph (reintentos, paginación, delta, descargas y subidas).
- **`Mail`**: envío de correos (con adjuntos de cualquier tamaño) vía Outlook.
- **`Mailbox`**: lectura de un buzón: buscar correos, descargarlos y descargar sus adjuntos.
- **`SharePoint`**: lectura y escritura de listas, y subida de archivos a bibliotecas.

## Instalación

Dentro de tus proyectos, agrégalo como dependencia desde git. Conviene fijar una versión (tag):

```bash
pip install git+https://github.com/MGC-Mexico/mgc-graph.git@v1.6.0
```

O en modo editable si lo estás desarrollando localmente:

```bash
pip install -e /ruta/a/mgc-graph
```

## Autenticación

Todo parte de `GraphAuth` + `GraphClient`, que se reutilizan para `Mail`, `Mailbox` y `SharePoint`:

```python
from mgc_graph import GraphAuth, GraphClient

auth = GraphAuth(
    tenant_id="...",
    client_id="...",
    client_secret="...",
)
client = GraphClient(auth)
```

Se recomienda tomar `tenant_id`, `client_id` y `client_secret` de variables de entorno, no dejarlos escritos en el código. `GraphAuth` también acepta `verify_ssl` (por defecto `True`).

## Cliente HTTP (`GraphClient`)

Métodos disponibles: `obtener`, `descargar`, `crear`, `actualizar`, `reemplazar`, `eliminar`, `subir_contenido`, `subir_fragmento`, `obtener_paginado` y `obtener_delta`. Las rutas son relativas a `https://graph.microsoft.com/v1.0`. Los errores se lanzan como `RequestError`.

## Enviar correos (`Mail`)

```python
from mgc_graph import Mail

mail = Mail(client, sender="notificaciones@mgcmexico.com")

mail.enviar(
    to="destinatario@ejemplo.com",
    subject="Reporte mensual",
    body="<p>Adjunto el reporte.</p>",
    cc=["copia@ejemplo.com"],
    attachments=[
        "C:/reportes/estado.pdf",                  # ruta en disco
        ("resumen.txt", b"contenido en memoria"),  # bytes en memoria
    ],
)
```

- `sender` es la cuenta remitente. Se deja fija por proyecto pero como parámetro, no hardcodeada dentro de la librería.
- `attachments` acepta rutas de archivo (`str`/`Path`) y/o tuplas `(nombre_archivo, bytes)`, mezclados en la misma lista.
- Los adjuntos de más de 3 MB se suben automáticamente por sesión de carga (borrador, subida por fragmentos y envío). El límite de Graph es 150 MB por adjunto.
- Para obtener el `id` del mensaje que se va a enviar, crea primero el borrador y despáchalo después:

```python
message_id = mail.crear(to="x@ejemplo.com", subject="Asunto", body="<p>Hola</p>")
mail.enviar(message_id=message_id)
```

- Si algo falla se lanza `MailError`.

## Leer un buzón (`Mailbox`)

```python
from datetime import date
from pathlib import Path
from mgc_graph import Mailbox

buzon = Mailbox(client, mailbox="credito@mgcmexico.com.mx")

# Buscar correos por asunto (contiene) y día
mensajes = buzon.buscar("Calculadora del", date(2026, 12, 1), "Inbox")

for msg in mensajes:
    # Descargar el correo completo (.eml)
    buzon.descargar_correo(msg["id"], Path("C:/correos/mensaje.eml"))

    # Listar adjuntos (solo metadatos) y descargar el que interese
    for adj in buzon.listar_adjuntos(msg["id"]):
        if not adj["isInline"] and adj["name"].lower().endswith(".xlsx"):
            datos = buzon.descargar_adjunto(msg["id"], adj["id"])  # bytes
            # o guardarlo directo en disco:
            buzon.descargar_adjunto(msg["id"], adj["id"], Path("C:/descargas") / adj["name"])
```

- `carpeta` acepta carpetas conocidas (`Inbox`, `Drafts`, `SentItems`, `DeletedItems`, `Outbox`, `JunkEmail`, `Archive`) o el id de una carpeta propia, que se obtiene con `obtener_id_carpeta("Nombre visible")`.
- `buscar` filtra por `sentDateTime` del día indicado **en UTC**. Un correo enviado por la tarde en hora de México puede caer en el día siguiente. Si no aparece, busca también el día siguiente.
- `listar_adjuntos` devuelve `id`, `name`, `contentType`, `size`, `isInline` y `@odata.type`, sin descargar el contenido. Los logos de las firmas vienen con `isInline=True`. El `size` que reporta Graph suele ser ligeramente mayor que los bytes reales descargados.
- `descargar_adjunto` siempre devuelve los bytes; si se pasa `destino`, además los escribe en disco. Sirve directo con pandas: `pd.read_excel(io.BytesIO(datos), sheet_name="Hoja")`.
- `eliminar(message_id)` borra un mensaje del buzón.
- Si algo falla se lanza `MailboxError`.

## SharePoint (`SharePoint`)

```python
from mgc_graph import SharePoint

sp = SharePoint(client, site_url="https://mgcmexico.sharepoint.com/sites/Cobranza")
```

**Listas**

```python
items = sp.obtener_elementos("Expedientes")

sp.crear_elemento("Expedientes", {"Title": "Cliente Nuevo", "Estatus": "Pendiente"})
sp.actualizar_elemento("Expedientes", item_id="123", fields={"Estatus": "Cerrado"})
sp.eliminar_elemento("Expedientes", item_id="123")
```

**Archivos en bibliotecas**

```python
# Desde disco o desde bytes en memoria
sp.subir_archivo("Cobranza/2026/reporte.pdf", "C:/reportes/reporte.pdf")
sp.subir_archivo("Cobranza/2026/notas.txt", b"contenido", biblioteca="Documentos compartidos")

sp.eliminar_archivo("Cobranza/2026/reporte.pdf")
```

- `subir_archivo` sobrescribe si el archivo ya existe. Hasta 4 MB sube en una sola petición; arriba de eso usa sesión de carga por fragmentos.
- `biblioteca` es `"Documentos compartidos"` por defecto.
- `site_url` es la URL completa del sitio. La librería resuelve internamente el `site_id` y lo cachea (igual que el `list_id` de cada lista y el `drive_id` de cada biblioteca).
- Si algo falla se lanza `SharePointError`.

## Estructura del paquete

```
src/mgc_graph/
├── __init__.py
├── auth.py          # GraphAuth
├── client.py        # GraphClient
├── constants.py
├── exceptions.py    # GraphError y subclases
├── mail.py          # Mail
├── mailbox.py       # Mailbox
└── sharepoint.py    # SharePoint
```

## Excepciones

Todas heredan de `GraphError`:

- `AuthenticationError`: falla al autenticarse contra Azure AD.
- `RequestError`: falla genérica al llamar Microsoft Graph.
- `MailError`: falla específica de `Mail`.
- `MailboxError`: falla específica de `Mailbox`.
- `SharePointError`: falla específica de `SharePoint`.

## Versiones

- **v1.6.0**: `Mailbox.listar_adjuntos` y `Mailbox.descargar_adjunto`.
- **v1.5.0**: `SharePoint.subir_archivo` y `SharePoint.eliminar_archivo`; `GraphClient.subir_contenido`.
- **v1.4.0**: adjuntos de más de 3 MB en `Mail` (sesión de carga); `GraphClient.subir_fragmento`.