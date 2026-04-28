# 📋 Session Tracker Skill — Rastreador de Progreso

Skill para Claude (Cowork) que genera un resumen estructurado del estado de tus proyectos y tareas al instante.

## ¿Qué hace?

Cada vez que escribes `/progress` (o frases como "¿en qué estaba?" o "¿qué me falta?"), la skill:

1. **Escanea** tu memoria persistente, archivos del workspace y conversación actual
2. **Clasifica** todas las tareas en 5 categorías
3. **Detecta huecos** en tareas que parecen completas pero les falta algo
4. **Recomienda** qué atacar primero y por qué

## Categorías del resumen

| Ícono | Categoría | Significado |
|-------|-----------|-------------|
| ✅ | Completadas | Evidencia concreta de que terminaron |
| ⚠️ | Con huecos | Casi listas pero les falta un detalle |
| 🔄 | En progreso | Empezadas pero sin terminar |
| ⏳ | Pendientes | Mencionadas pero sin empezar |
| 💀 | Descartadas | Canceladas o reemplazadas |

## Instalación

1. Descarga el archivo `session-tracker.skill`
2. Ábrelo con Claude desktop (Cowork mode)
3. Haz clic en **Save skill**

## Uso

Escribe en cualquier sesión de Claude:

```
/progress
```

O cualquiera de estas frases:
- "¿en qué estaba?"
- "muéstrame mi progreso"
- "¿qué tengo pendiente en [proyecto]?"
- "ponme al día"
- "¿qué me falta?"

## Ejemplo de salida

📋 RESUMEN DE PROGRESO — Mi Proyecto

✅ COMPLETADAS
• Landing page — entregada y confirmada por el cliente

⚠️ COMPLETADAS PERO CON HUECOS
• Email de bienvenida — escrito pero nunca enviado a revisión

🔄 EN PROGRESO
• Campaña de redes sociales — copy listo, falta diseño

⏳ PENDIENTES
• Configurar automatización con Make.com

🎯 RECOMENDACIÓN PARA ESTA SESIÓN
Empieza por: revisar el email de bienvenida
Por qué: está casi listo, 10 minutos y queda cerrado

---

Creado con [Claude Cowork](https://claude.ai) · Skill by Chueckoe
