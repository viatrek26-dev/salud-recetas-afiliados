---
name: catalogo-amazon
description: Gestiona, estructura y audita catalogo/amazon.md y recursos de afiliados (Amazon y Hotmart) para salud y recetas saludables, verificando enlaces, avisos legales y tono responsable.
---

Usa estas reglas cada vez que crees, edites o audites `catalogo/amazon.md` o sincronices recursos/enlaces con `index.html`, considerando tanto productos de Amazon como posibles cursos o recursos de Hotmart:

1. **Enfoque exclusivo en salud y recetas saludables:**
   - Solo registra productos, recetas o cursos coherentes con salud general, hábitos cotidianos y recetas saludables.
   - Si aún no hay enlaces o productos definitivos, mantén entradas en estado `pendiente` con marcadores claros (`TODO_ASIN`, `TODO_AMAZON_URL`, `TODO_AMAZON_TAG`, `TODO_HOTMART_URL`) sin inventar enlaces ni datos reales.

2. **Honestidad y tono responsable:**
   - Nunca finjas haber probado un producto físico en carne propia si no ocurrió, ni inventes testimonios o resultados garantizados.
   - No escribas promesas médicas exageradas, curas milagrosas ni afirmaciones que suenen a diagnóstico o tratamiento médico.
   - Vincula cada producto o recurso a un uso práctico, una receta o un hábito cotidiano de forma realista.

3. **Auditoría de enlaces y avisos antes de publicar:**
   - Comprueba que cada ítem marcado como `aprobado` tenga su enlace válido (y su `ASIN` + `tag` de afiliado si es de Amazon, o enlace/identificador de afiliado si es de Hotmart), sin dejar marcadores `TODO_` ni espacios vacíos.
   - Verifica que el aviso de afiliado (cuando haya enlaces activos) y la nota informativa de salud (no sustituye consejo médico) estén visibles en `index.html`.

4. **Seguridad y orden en Git:**
   - No incluyas claves de API, tokens, contraseñas ni datos sensibles en ningún archivo.
   - Al terminar una edición o auditoría, entrega un resumen claro con los ítems aprobados, los pendientes o con observaciones, y recuérdame revisar con `git status` antes de hacer `commit` y `push`.
