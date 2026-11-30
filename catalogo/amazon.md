# Catálogo de recursos de afiliado — Salud y recetas saludables (plantilla)

> **Estado:** plantilla. Todavía no hay productos ni cursos definitivos; todas las filas están en `pendiente`.
> Solo los recursos con estado `aprobado` pueden usarse en `index.html`, guiones o redes.

## Reglas rápidas (resumen de CLAUDE.md)

**Amazon** (`origen: amazon`)
- **Enlace:** `https://www.amazon.com/dp/ASIN?tag=TU_TAG`. También vale el enlace corto oficial `amzn.to` de SiteStripe. **Nunca** acortadores externos (Bitly, TinyURL…).
- **Aviso junto al enlace:** "Como Asociado de Amazon, gano dinero con las compras que cumplan los requisitos."
- **Sin precios:** "consulta el precio actual en el enlace".

**Hotmart** (`origen: hotmart`)
- **Enlace:** solo tu HotLink de afiliado (`https://go.hotmart.com/...`).
- **Aviso junto al enlace:** "Este enlace es de afiliado: si compras, recibo una comisión sin coste extra para ti."
- **Restricciones del productor:** respetarlas (anuncios, uso del nombre…) y anotarlas en "Notas".

**Para ambos**
- **Datos reales:** nada de inventar nombres, identificadores, valoraciones ni enlaces. Si falta un dato, se deja su marcador `TODO_…`.
- **Sin experiencias inventadas:** si no has usado el producto o hecho el curso, escribe "No probado"; la descripción va "según el fabricante" o "según el productor".
- **Sin promesas médicas ni resultados garantizados:** el beneficio describe un uso práctico, una receta o un hábito, nunca que cure, trate o prevenga algo, ni cifras como "pierde X kg".
- **Suplementos:** solo formato y composición, y siempre con el aviso de salud.

## Cómo rellenar cada campo

| Campo | Qué poner | Marcador mientras falte |
|---|---|---|
| ID | `R-001`, `R-002`… (correlativo) | — |
| Recurso / producto | Nombre exacto de la ficha de Amazon o de la página de Hotmart | `TODO_NOMBRE` |
| Origen | `amazon` o `hotmart` | — |
| Identificador | **Amazon:** ASIN de 10 caracteres · **Hotmart:** ID o código del HotLink | `TODO_ASIN` / `TODO_HOTMART_ID` |
| Enlace de afiliado | **Amazon:** `https://www.amazon.com/dp/ASIN?tag=TU_TAG` · **Hotmart:** `https://go.hotmart.com/...` | `TODO_AMAZON_URL` (con `TODO_AMAZON_TAG`) / `TODO_HOTMART_URL` |
| Beneficio / receta o hábito | Para qué sirve en la rutina saludable y con qué receta o hábito se relaciona | — |
| Valoración | Amazon: estrellas y reseñas de la ficha · Hotmart: valoración o garantía, si se muestra | `—` |
| Estado | `pendiente` (en revisión) o `aprobado` (listo para publicar) | `pendiente` |
| Verificado | Fecha en que comprobaste los datos (AAAA-MM-DD) | — |
| Notas | "No probado" / "Probado por mí", restricciones del productor, quejas frecuentes | — |

---

## Recursos

| ID | Recurso / producto | Origen | Identificador | Enlace de afiliado | Beneficio / receta o hábito | Valoración | Estado | Verificado | Notas |
|---|---|---|---|---|---|---|---|---|---|
| R-001 | TODO_NOMBRE (recipientes herméticos para meal prep) | amazon | TODO_ASIN | `TODO_AMAZON_URL` → `https://www.amazon.com/dp/TODO_ASIN?tag=TODO_AMAZON_TAG` | Repartir las raciones de la semana (ensalada de garbanzos) | — | pendiente | — | — |
| R-002 | TODO_NOMBRE (báscula de cocina digital) | amazon | TODO_ASIN | `TODO_AMAZON_URL` → `https://www.amazon.com/dp/TODO_ASIN?tag=TODO_AMAZON_TAG` | Seguir las cantidades de las recetas y preparar raciones similares | — | pendiente | — | — |
| R-003 | TODO_NOMBRE (centrifugadora de ensalada) | amazon | TODO_ASIN | `TODO_AMAZON_URL` → `https://www.amazon.com/dp/TODO_ASIN?tag=TODO_AMAZON_TAG` | Lavar y escurrir hojas verdes para ensaladas de varios días | — | pendiente | — | — |
| R-004 | TODO_NOMBRE (guía de planificación de comidas) | hotmart | TODO_HOTMART_ID | `TODO_HOTMART_URL` | Hábito: planificar menús y la lista de la compra semanal | — | pendiente | — | — |
| R-005 | TODO_NOMBRE (curso de cocina saludable) | hotmart | TODO_HOTMART_ID | `TODO_HOTMART_URL` | Aprender técnicas básicas y recetas equilibradas | — | pendiente | — | — |

Las filas coinciden con las tarjetas de "Recursos recomendados" de `index.html` (R-001 a R-003 en Utensilios de cocina; R-004 y R-005 en Guías y cursos digitales).

Categorías sugeridas: Meal prep · Utensilios · Electrodomésticos · Despensa saludable · Suplementos (con aviso de salud) · Guías y cursos

---

## Checklist para pasar un recurso de `pendiente` a `aprobado`

- [ ] No queda ningún `TODO_` en la fila.
- [ ] **Amazon:** el ASIN tiene 10 caracteres, abre la ficha correcta y el enlace lleva tu tag, sin acortadores externos.
- [ ] **Hotmart:** el enlace es tu HotLink de afiliado y has anotado las restricciones del productor.
- [ ] La valoración está copiada de la fuente, con su fecha de verificación.
- [ ] El beneficio sale del fabricante o productor y no es una afirmación médica ni un resultado garantizado.
- [ ] Las notas dicen si lo has probado o no.
- [ ] Es un recurso de salud o cocina saludable (nada de tecnología).
- [ ] En `index.html` está activado el aviso de afiliado del bloque que corresponda (Amazon o Hotmart).
