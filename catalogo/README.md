# Catálogo de enlaces de afiliado

Aquí se guardan **todos** los enlaces que se pueden usar en el contenido. Los comandos (`/guion-salud`, `/guion-tech`, `/pack-redes`) y los subagentes leen solo de estos archivos: si un enlace no está aquí, se marcará como `[ENLACE PENDIENTE]`.

| Archivo | Contenido |
|---|---|
| `amazon.md` | Productos de Amazon, separados por Perfil 1 y Perfil 2 |
| `hotmart.md` | Productos digitales de Hotmart, separados por Perfil 1 y Perfil 2 |

## Cómo añadir un producto de Amazon
1. Abre el producto en Amazon con tu sesión de Asociado iniciada.
2. Usa la barra **SiteStripe → Obtener enlace** (texto). Copia el enlace completo o el corto oficial `amzn.to`.
3. Comprueba que el enlace contiene `tag=jorgeayala26-20` (o que es un `amzn.to` generado por SiteStripe).
4. Añade una fila en la tabla del perfil correcto en `amazon.md`.

**Nunca** pases el enlace por Bitly, TinyURL ni otro acortador externo.

## Cómo añadir un producto de Hotmart
1. En Hotmart → *Mis afiliaciones* → producto → copia tu **enlace de afiliado** (HotLink).
2. Añade una fila en la tabla del perfil correcto en `hotmart.md`, con la comisión y la página de ventas.

## Estados
- `activo` — se puede usar en contenido.
- `pausado` — no usar temporalmente (sin stock, cambio de comisión, etc.).
- `retirado` — no usar; se mantiene solo como histórico.
