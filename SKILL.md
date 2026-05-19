---
name: book-historical-rigor
description: >
  Metodología de verificación histórica y presentación rigurosa de información extraída de libros.
  USE WHEN el usuario va a presentar, citar, resumir o usar información de un libro en un proyecto
  propio (sitio web, ensayo, presentación, documentación técnica, post de blog, artículo, charla,
  video, hilo de redes sociales, reporte). También aplica cuando el usuario está sintetizando varios
  libros para construir un proyecto editorial (árbol genealógico, mapa conceptual, panorama de un
  campo), cuando documenta tradiciones culturales o históricas basadas en literatura especializada,
  cuando escribe biografías o memorias basadas en testimonios, cuando reconstruye procesos históricos,
  o cuando duda sobre cómo presentar una afirmación encontrada en un libro. Triggers explícitos:
  "voy a citar X libro", "estoy escribiendo sobre [tema histórico] basado en [autor]", "cómo presento
  esto sin equivocarme", "qué tan rigurosamente puedo afirmar X", "estoy haciendo un proyecto basado
  en este libro". NO aplica para evaluar si un libro vale la pena leer (eso es book-eval); NO aplica
  para ficción/narrativa; NO aplica para citas decorativas o aforismos sueltos sin pretensión histórica.
---

# book-historical-rigor

Metodología de verificación histórica derivada de la lectura crítica de los troncales etnomusicológicos peruanos (Bolaños et al. 2007, Romero 2002). Sirve para **presentar información de libros en proyectos propios** con probidad epistémica — sin heredar errores del libro fuente.

## Principio rector

Los libros NO pasan por fact-checking sistemático como las revistas científicas. La responsabilidad de verificar recae en quien presenta. Si presentas información de un libro **sin verificarla**, heredas el error con tu firma.

Esta metodología NO exige verificar todo. Exige **saber qué nivel de certeza tiene cada afirmación que presentas** y marcarlo retóricamente al lector.

## Cuándo invocar esta skill

| Situación | Acción |
|-----------|--------|
| Voy a escribir un post citando un libro | Aplicar protocolo de presentación |
| Estoy haciendo un proyecto editorial basado en varios libros | Aplicar protocolo + triangulación |
| Tengo un dato del libro pero no estoy seguro | Aplicar contraste de fuentes + nivel de evidencia |
| Voy a presentar una "tradición" o un "hecho histórico" | Distinguir supervivencia vs. reconstrucción |
| Hay debate académico sobre el tema | Documentar contradicciones, no promediar |
| El libro es de un pionero del campo | Re-examinar con sospecha; balancear con sucesores |
| Documentaré la desaparición o cambio de algo | Buscar cadena causal económica, no "modernidad genérica" |

## Los 10 protocolos (núcleo)

### 1. Triangulación de fuentes
Ninguna fuente sola basta. Para cada afirmación importante identificar **tres ejes** de fuente independiente: objetos materiales / iconografía o documentos / testimonios o crónicas. Si solo hay uno, marcarla como hipótesis. *(Ver `references/01-triangulacion.md`)*

### 2. Contraste sistemático
Cuando hay varias fuentes, **leer en contraste, nunca por separado**. Las contradicciones son información, no problema. Documentar la divergencia en lugar de promediar. *(Ver `references/02-contraste-fuentes.md`)*

### 3. Lectura del silencio archivístico
Lo que NO aparece en la documentación también es dato. La ausencia tiene autor. Nombrarla explícitamente. *(Ver `references/03-silencio-archivistico.md`)*

### 4. Probidad epistémica retórica
Marcar verbalmente cada afirmación en uno de tres niveles: **evidencia directa / inferencia razonable / hipótesis especulativa**. Si terminas un párrafo sin que el lector sepa el nivel de cada afirmación, has fallado. *(Ver `references/04-probidad-epistemica.md`)*

### 5. Cadena causal económica concreta
Cuando una práctica desaparece o cambia, casi nunca es "modernidad genérica". Identificar la cadena: X reemplazado por Y por presión de Z. *(Ver `references/05-cadena-causal.md`)*

### 6. Re-examinar pioneros con sospecha
Lo que los pioneros del campo afirmaron suele estar sobre-simplificado. Sus sucesores los matizan o refutan. Balancear sus citas. *(Ver `references/06-pioneros.md`)*

### 7. Buscar el archivo paralelo
El lugar donde se produjo algo NO necesariamente es donde se conserva. Buscar en archivos colaterales antes de declarar "no hay documentación". *(Ver `references/07-archivo-paralelo.md`)*

### 8. Distinguir supervivencia de reconstrucción
Una "tradición" con hueco documentario de 50+ años NO es supervivencia, es **reconstrucción del s. XX**. Eso no la desmerece — pero el lector debe saberlo. *(Ver `references/08-supervivencia-reconstruccion.md`)*

### 9. Estudios de caso acumulativos antes de síntesis
La síntesis ambiciosa se construye desde los casos. Resistir la tentación del índice maestro inicial. *(Ver `references/09-casos-acumulativos.md`)*

### 10. Método retrospectivo en campos sin fuentes
Cuando el material primario es escaso, **escribir desde el presente hacia atrás** es legítimo si se declara. *(Ver `references/10-metodo-retrospectivo.md`)*

## Workflow operativo: protocolo de presentación de información de libros

Cuando el usuario está por presentar información de un libro, aplicar este checklist en tres fases:

### Fase 1 — Antes de escribir
1. Identificar el **nivel de evidencia** de cada afirmación que va a hacer (directa / inferencia / hipótesis).
2. Buscar **al menos una fuente secundaria** independiente que confirme o contradiga.
3. Verificar si hay **debate académico** sobre el tema.
4. Listar las afirmaciones del libro que **no pudo contrastar** — no descartarlas, pero marcarlas.

### Fase 2 — Al escribir
5. **Atribuir explícitamente** cada afirmación a su fuente ("según Quezada", "Romero sostiene que").
6. **Distinguir verbalmente** los tres niveles de evidencia.
7. **Documentar contradicciones** entre fuentes; no promediar.
8. **Marcar reconstrucciones declaradas** como tales, no como tradiciones.
9. **Nombrar cadenas causales económicas** concretas detrás de cambios culturales.
10. **Confesar los huecos** del archivo.

### Fase 3 — Antes de publicar
11. Revisar si los **pioneros del campo están sobre-citados** — balancear.
12. **Verificar al menos un dato concreto** (fecha, autor, lugar, cita) en archivo paralelo.
13. Marcar lo "tradicional" que en realidad es del s. XX.
14. **Listar las preguntas abiertas** que la presentación deja sin responder.

## Templates listos para usar

| Para | Plantilla |
|------|-----------|
| Ficha de verificación de un dato | `templates/ficha-verificacion.md` |
| Bloque-presentación de info de libro | `templates/presentacion-bloque.md` |
| Documento completo basado en libros | `templates/documento-rigoroso.md` |
| Lista de fuentes triangulada | `templates/triangulacion.md` |

## Formato de presentación rigurosa (siempre incluir)

Cada bloque de información tomado de un libro debe incluir:

```markdown
[Afirmación clara y autocontenida]

**Fuente**: [autor, año, página]
**Nivel de evidencia**: [directa | inferencia razonable | hipótesis especulativa]
**Triangulación**: [otras fuentes que confirman/contradicen, o "fuente única"]
**Debate**: [posiciones contrarias si las hay, o "consenso aparente"]
**Huecos**: [lo que la fuente no responde]
```

Si el bloque es para audiencia general (no académica), esta info puede ir como notas al pie / tooltip, no como cuerpo principal. Pero **debe estar disponible**.

## Frases-tipo según nivel de evidencia

**Evidencia directa**: "se conserva el manuscrito de X", "la grabación de campo de Y registra Z", "el documento original muestra que..."

**Inferencia razonable**: "según [autor]", "los estudios de [autor] sostienen que", "la lectura más aceptada del campo es que...", "es probable que..."

**Hipótesis especulativa**: "se ha sugerido que", "queda abierto si", "una hipótesis aún no probada es", "podría tratarse de...", "no hay evidencia conclusiva pero..."

**Cuidado con**: "se sabe que" (suele encubrir inferencias), "todo el mundo acepta" (suele encubrir consenso reciente revisable), "tradicionalmente se ha dicho" (suele introducir lo que el autor va a refutar — confirmar si es eso).

## Anti-patrones (cosas a NO hacer)

- **Promediar fuentes que se contradicen**: documentar la contradicción en lugar.
- **Presentar reconstrucciones del XX como tradiciones milenarias**: nombrar al reconstructor.
- **Atribuir cambios culturales a "modernidad genérica"**: nombrar la cadena causal económica concreta.
- **Citar a un pionero sin balance**: incluir al menos un autor que lo matice.
- **Decir "se sabe que"**: ese verbo encubre el nivel de evidencia real.
- **Asumir que el archivo del centro tiene toda la información**: buscar en archivos paralelos.
- **Empezar por la síntesis ambiciosa**: construir desde los casos.

## Casos de aplicación

Esta skill sirve para:

- **Proyecto web cultural** (árbol genealógico de la música peruana, sitio scrollytelling, mapa interactivo de un campo).
- **Reportes técnicos basados en literatura sectorial** (white papers, análisis de mercado, papers académicos divulgativos).
- **Presentaciones de productos basadas en historia del campo** (charla técnica que cita autores).
- **Documentación de incidentes de seguridad** (triangulación de testimonios, distinción evidencia/inferencia, cadena causal).
- **Reconstrucción de historia de un proyecto open source** (archivo paralelo en mailing lists, IRC, Wayback Machine).
- **Biografía o memoria basada en testimonios** (silencio archivístico, contraste de testimonios).
- **Posts de divulgación basados en libros académicos** (atribución, balance de pioneros).

## Conexión con `book-eval`

| Skill | Pregunta que responde |
|-------|------------------------|
| **book-eval** | ¿Vale la pena leer este libro? ¿Es confiable la fuente? |
| **book-historical-rigor** (esta) | Tengo info del libro y voy a presentarla — ¿cómo presento con rigor sin heredar errores? |

Son complementarias. Si **book-eval** dice que el libro es confiable, **book-historical-rigor** te ayuda a presentarlo bien. Si **book-eval** detectó problemas en el libro, **book-historical-rigor** te ayuda a usarlo con la cautela explícita debida.

## Origen y casos fundadores

Esta metodología emerge de la lectura crítica de:
- César Bolaños et al. — *La música en el Perú* (Fondo Editorial Filarmonía, 2007, 2ª ed.)
- Raúl R. Romero (ed.) — *Sonidos Andinos: una antología de la música campesina del Perú* (PUCP/IRA, 2002)

Casos fundadores documentados en `references/casos-fundadores.md`:
- El "festejo afroperuano moderno" como invención del s. XX, no supervivencia colonial.
- La pentafonía universal como afirmación de Castro y Alviña que Sas y Vega refutaron.
- La obra de Torrejón conservada en Cuzco y Sucre, no en Lima donde se compuso.
- El *trigu wanka* desaparecido por la Maltería Cusco en 1980.
- La controversia Garcilaso vs. Guamán Poma sobre el Inti Raymi (junio vs. diciembre).
- El *El cóndor pasa* (1913) de Alomía Robles como adaptación de la cashua jaujina.
