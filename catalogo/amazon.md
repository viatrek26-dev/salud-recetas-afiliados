# Catálogo Amazon — Salud y recetas saludables (plantilla)

> **Estado:** plantilla vacía. Todavía no hay productos dados de alta.
> Solo los productos con estado `aprobado` pueden usarse en `index.html`, guiones o redes.

## Reglas rápidas (resumen de CLAUDE.md)

- **Enlace:** `https://www.amazon.com/dp/ASIN?tag=TU_TAG`. También vale el enlace corto oficial `amzn.to` de SiteStripe. **Nunca** acortadores externos (Bitly, TinyURL…).
- **Aviso junto al enlace:** "Como Asociado de Amazon, gano dinero con las compras que cumplan los requisitos."
- **Sin precios:** no anotar precios aquí ni en el contenido; usar "consulta el precio actual en el enlace".
- **Datos reales:** nombre, ASIN, calificación y reseñas se copian de la ficha de Amazon el día de la verificación. No inventar.
- **Sin experiencias inventadas:** si no has usado el producto, escribe "No probado"; los beneficios van "según el fabricante".
- **Sin promesas médicas:** el beneficio describe un uso práctico o un hábito (organizar comidas, cocinar con menos aceite…), nunca que cure, trate o prevenga algo.
- **Suplementos:** solo formato y composición, y siempre con el aviso de salud.

## Cómo rellenar cada campo

| Campo | Qué poner | Ejemplo de formato |
|---|---|---|
| ID | `S-001`, `S-002`… (correlativo) | `S-001` |
| Producto | Nombre tal como aparece en la ficha de Amazon | — |
| ASIN | 10 caracteres alfanuméricos de la ficha ("Detalles del producto") | `B0XXXXXXXX` |
| Calificación | Estrellas que muestra la ficha | `4,6 ★` |
| Reseñas | Número de valoraciones de la ficha | `12.345` |
| Beneficio / hábito asociado | Para qué sirve en la rutina saludable (según el fabricante) | "Preparar raciones de la semana" |
| Estado | `pendiente` (en revisión) o `aprobado` (listo para publicar) | `pendiente` |
| Enlace con tag | Enlace completo con tu ID de afiliado | `https://www.amazon.com/dp/ASIN?tag=TU_TAG` |
| Verificado | Fecha en que comprobaste los datos (AAAA-MM-DD) | — |
| Notas | "No probado" / "Probado por mí", quejas frecuentes, avisos | — |

---

## Productos

| ID | Producto | ASIN | Calificación | Reseñas | Beneficio / hábito asociado | Estado | Enlace con tag | Verificado | Notas |
|---|---|---|---|---|---|---|---|---|---|
| S-001 |  |  |  |  |  |  |  |  |  |
| S-002 |  |  |  |  |  |  |  |  |  |
| S-003 |  |  |  |  |  |  |  |  |  |

Categorías sugeridas: Meal prep · Utensilios · Electrodomésticos · Despensa saludable · Suplementos (con aviso de salud)

---

## Checklist para pasar un producto de `pendiente` a `aprobado`

- [ ] El ASIN tiene 10 caracteres y abre la ficha correcta en amazon.com.
- [ ] El enlace lleva tu tag y no usa ningún acortador externo.
- [ ] La calificación y las reseñas están copiadas de la ficha, con su fecha de verificación.
- [ ] El beneficio sale de la ficha del fabricante y no es una afirmación médica.
- [ ] Las notas dicen si lo has probado o no.
- [ ] El producto es de salud o cocina saludable (nada de tecnología).
