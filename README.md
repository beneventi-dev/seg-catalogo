# SEG: afirmaciones de seguridad verificadas

Catálogo de afirmaciones de seguridad que circulan en reels y redes sociales, cotejadas contra la documentación original (OWASP, CWE, RFC, MDN y documentación oficial de frameworks).

Su objetivo es que un agente de desarrollo pueda revisar un proyecto y responder si cada punto está **Cubierto**, **No cubierto** o **No aplica**.

## Cómo usar este catálogo

- Cada entrada es un **punto a revisar o validar** en tu propio contexto, no una instrucción a seguir al pie de la letra. Antes de aplicarlo, comprueba que corresponde a tu caso, tu stack y la versión de tus herramientas.
- **Referencia obligatoria:** si usas una entrada (en código, una revisión, un documento o la respuesta de un agente), cítala por su identificador, por ejemplo `SEG-AUT-001`, y menciona sus referencias.
- Este repositorio no contiene resultados de auditorías de proyectos. Esos resultados son información sensible y se quedan en cada proyecto.

## Estructura

- `catalogo/indice.md`: lista de todas las entradas con su estado.
- `catalogo/SEG-XXX-000.md`: una entrada por archivo.
- `skill/seg-verificador-seguridad/SKILL.md`: skill para agentes (Claude) que lee este catálogo.
- `CHANGELOG.md`: historial de cambios.

## Formato de cada entrada

Identificador (`SEG-TEMA-número`, no cambia aunque la entrada se edite), estado, punto a revisar, por qué, aplicabilidad, límites, cómo validarlo, referencias, origen y fecha de última revisión.

**Estados:**
- **Verificado:** las referencias respaldan la afirmación.
- **Parcial:** la respaldan con matices o solo en ciertos contextos.
- **En disputa:** las referencias la contradicen o no hay consenso.

**Temas:** AUT (autenticación y sesiones), INY (inyección), CFG (configuración), DEP (dependencias), CRY (criptografía), DAT (datos sensibles), API (APIs).

## Cómo contribuir

1. Abre un pull request con un archivo nuevo en `catalogo/` usando el formato de las entradas existentes.
2. Cada referencia debe apuntar a documentación original y haber sido revisada. La fuente de la afirmación (el reel) no cuenta como evidencia.
3. Actualiza `catalogo/indice.md` y `CHANGELOG.md`.

## Revisión periódica

Las entradas se revisan contra sus fuentes al menos cada seis meses, porque los estándares y frameworks cambian.
