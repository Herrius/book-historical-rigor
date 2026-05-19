# Bloque-presentación de información de libro

> Plantilla para un bloque de información (párrafo, sección corta, slide) que presenta información extraída de un libro con rigor histórico. Para uso en sitios web, ensayos, docs técnicos, presentaciones.

## Estructura mínima del bloque

```markdown
[Título o tema del bloque]

[Afirmación principal — clara, autocontenida, en una frase si es posible]

**Fuente**: [autor, año, página]
**Nivel de evidencia**: [directa | inferencia razonable | hipótesis especulativa]
**Triangulación**: [otras fuentes que confirman/contradicen, o "fuente única"]
**Debate**: [posiciones contrarias si las hay, o "consenso aparente"]
**Huecos**: [lo que la fuente no responde]
```

## Versión expandida del bloque

Para usar cuando la presentación es para audiencia académica o cuando el tema lo amerita:

```markdown
## [Tema]

### Afirmación
[Afirmación clara y autocontenida]

### Fuente principal
[Autor, año, página exacta. Cita textual si es relevante.]

### Triangulación
- **Confirma**: [otras fuentes que sostienen lo mismo]
- **Contradice**: [fuentes que sostienen lo contrario]
- **No aborda**: [fuentes que se esperaría que abordaran pero no lo hacen]

### Nivel de evidencia
[Directa / inferencia razonable / hipótesis especulativa, con justificación]

### Estado del debate
[Consenso, disputa activa, lectura clásica vs. revisión moderna, etc.]

### Cadena causal (si aplica)
[Para cambios culturales/históricos: pasos específicos, no abstracciones]

### Distinción supervivencia/reconstrucción (si aplica)
[Para "tradiciones": cadena documentaria completa o no]

### Huecos y preguntas abiertas
[Lo que el bloque NO responde y debería responderse en investigación futura]
```

## Versión para audiencia general (web pública, divulgación)

Mantener el rigor pero sin abrumar:

```markdown
[Afirmación clara]

[Frase con atribución suave: "Según [autor]" o "El estudio clásico de [autor] sostiene"]

[Si hay debate o matiz: "Otros investigadores como [autor] han matizado esto en [forma breve]"]

[Si hay reconstrucción: "Esta forma actual se consolidó en [década] con [autor], a partir de [precedentes]"]

---
*Fuentes: [lista breve al final del bloque o tooltip]*
```

## Ejemplos aplicados

### Ejemplo 1 — Para audiencia académica

> ### El festejo afroperuano como reconstrucción del s. XX
>
> **Afirmación**: La forma musical del festejo afroperuano contemporáneo es resultado de un proceso de reconstrucción inventiva iniciado en la década de 1940, no de transmisión continua desde la colonia.
>
> **Fuente principal**: Chalena Vásquez, *La práctica musical de la población negra en el Perú*, Casa de las Américas, 1982, p. 43. Citada por Raúl R. Romero en *La música en el Perú* (Cap V), 2007, p. 265.
>
> **Triangulación**:
> - **Confirma**: Romero (Cap V) coincide; Feldman *Black Rhythms of Peru* (2007) lo confirma desde otro ángulo metodológico.
> - **No aborda**: ningún cronista colonial registra "festejo" como género específico.
> - **Antecedentes diferentes**: villancicos de negros (Araujo s. XVII) y géneros afros coloniales documentados (alcatraz, panalivio, ingá) **desaparecieron a fines del XIX** sin transmisión continua al festejo moderno.
>
> **Nivel de evidencia**: Inferencia razonable bien documentada. Vásquez es la fuente más sólida; el hueco documentario es objetivo.
>
> **Estado del debate**: Consenso académico (Vásquez, Romero, Feldman). La presentación popular y turística aún lo presenta como tradición continua.
>
> **Distinción supervivencia/reconstrucción**: Reconstrucción declarada (Vásquez nombra al compositor criollo de los '40, aunque no lo identifica individualmente; el revival sistemático lo realizan la Compañía Pancho Fierro y Nicomedes y Victoria Santa Cruz desde los '50).
>
> **Huecos**: identificar al compositor de los '40; documentar el proceso de circulación del nombre "festejo" antes de 1950.

### Ejemplo 2 — Para audiencia general (web pública)

> **El cóndor pasa: composición sobre tema popular**
>
> La obra más conocida de Daniel Alomía Robles (1913) construye su famosa cashua final sobre un canto de amor jaujino: *Huk urpichatam uywakarkani*. Alomía conservó los tres primeros compases del original y compuso una melodía nueva a partir de ahí.
>
> No es ni puro folclor (es composición de Alomía) ni invención sin raíces (la melodía base es del valle del Mantaro). El propio canto jaujino fue publicado años después en el clásico *La música de los incas* de los D'Harcourt (París, 1925).
>
> *Fuente: Enrique Pinilla, "La música en el siglo XX", en La música en el Perú (Fondo Editorial Filarmonía, 2007), p. 140.*

### Ejemplo 3 — Para slide de presentación

Slide con datos:
> ## Pentafonía andina: la afirmación que se sostuvo y la que no
>
> **Castro 1898 + Alviña 1909 + D'Harcourt 1925**: música andina universalmente pentatónica
>
> **Sas 1938 + Vega 1932**: antaras prehispánicas muestran semitonos y cuartos de tono
>
> **Holzmann 1968**: música andina viva usa escalas de 3 a 6 sonidos
>
> Hoy: pentatonía = UNA estructura entre varias, no universal
>
> *Por qué importa: citar a los pioneros sin sus refutadores es heredar un error de 1898.*

## Lista de control antes de publicar el bloque

- [ ] **¿Atribuyo cada afirmación a su fuente exacta?**
- [ ] **¿Marqué el nivel de evidencia de cada afirmación?**
- [ ] **¿Documenté contradicciones entre fuentes (si las hay)?**
- [ ] **¿Identifiqué la cadena causal económica (si aplica)?**
- [ ] **¿Distinguí reconstrucción de supervivencia (si aplica)?**
- [ ] **¿Balanceé pioneros con sucesores (si cito pioneros)?**
- [ ] **¿Nombré al menos un hueco/pregunta abierta?**
- [ ] **¿Evité frases-trampa ("se sabe que", "todo el mundo acepta", "obviamente")?**
- [ ] **¿Verifiqué al menos un dato concreto (fecha, autor, lugar) en archivo paralelo?**

Si los 9 ítems están marcados, el bloque cumple con la metodología de verificación histórica.

## Plantillas de cierre

### Para invitar a la lectura crítica
> *Esta presentación se basa en [fuentes principales]. Los huecos y preguntas abiertas se indican explícitamente para invitar a la verificación independiente y a la investigación adicional.*

### Para indicar provisionalidad
> *Esta lectura es provisional. Nuevas fuentes o estudios pueden refinarla o refutarla. Se actualizará cuando aparezca evidencia adicional.*

### Para indicar limitaciones
> *Las fuentes consultadas cubren [X]. No se ha podido acceder a [Y]. Las afirmaciones sobre [Y] son hipótesis basadas en las fuentes disponibles, no conclusiones verificadas independientemente.*
