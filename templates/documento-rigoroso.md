# Documento completo basado en libros — plantilla rigurosa

> Plantilla para documentos largos (artículos, capítulos web, ensayos, secciones de proyectos) que se construyen sobre información extraída de libros. Aplica los 10 protocolos en estructura completa.

## Frontmatter

```yaml
---
título: [Título del documento]
autor: [tu nombre]
fecha: [fecha de publicación]
fuentes_principales:
  - [Autor, Año] - [Título] - [Editorial]
  - [Autor, Año] - [Título] - [Editorial]
estado: [borrador | revisado | publicado]
metodología: book-historical-rigor v1
huecos_declarados:
  - [hueco 1]
  - [hueco 2]
revisiones_pendientes:
  - [pendiente 1]
---
```

## Estructura sugerida

### 1. Apertura — Declaración metodológica (1-2 párrafos)

Indicar al lector:
- Qué fuentes principales se usan.
- Qué método se sigue (cronológico, retrospectivo, temático).
- Qué NO cubre el documento (delimitar alcance).
- Qué nivel de rigor se aplica (con referencia explícita a la metodología si es apropiado).

**Plantilla**:
> Este documento se basa principalmente en [fuentes]. Adopta el método [tipo] para presentar [tema]. NO cubre [X, Y] — esas materias requieren tratamiento separado. Cada afirmación se atribuye a su fuente y se marca con su nivel de evidencia. Los huecos y debates se documentan explícitamente.

### 2. Contexto (opcional, breve)

Si el lector necesita orientación previa: dar el mínimo necesario, atribuido a fuentes.

### 3. Cuerpo — Bloques de presentación

Cada bloque de información sigue la plantilla `presentacion-bloque.md`. Para documentos largos:

- **Bloques de evidencia directa**: presentar primero, son las anclas firmes del argumento.
- **Bloques de inferencia razonable**: presentar después, conectando a los anclas.
- **Bloques de hipótesis especulativa**: presentar marcados como tales, frecuentemente al final.

**Cadencia recomendada**:
1. Afirmación clara.
2. Atribución a la fuente con detalle suficiente.
3. Si hay matices, presentarlos en el mismo párrafo.
4. Si hay contradicción con otra fuente, presentarla.
5. Si hay hueco o pregunta abierta, declararla.
6. Cierre que conecta al siguiente bloque.

### 4. Sección de fuentes y método

Al final del documento (no al inicio):

```markdown
## Fuentes y método

### Fuentes principales
1. [Autor, Año] — [Título completo]. [Editorial, lugar]. [Páginas relevantes].
2. ...

### Fuentes secundarias consultadas
[Otras citadas o que respaldan triangulaciones]

### Archivos paralelos consultados
[Si se buscó material en archivos colaterales, decir cuáles]

### Niveles de evidencia
- Las afirmaciones marcadas como **evidencia directa** se respaldan en [N] fuentes verificables.
- Las afirmaciones marcadas como **inferencia razonable** se respaldan en [N] interpretaciones académicas con consenso.
- Las afirmaciones marcadas como **hipótesis** se presentan como tales y requieren verificación adicional.

### Debates activos en el campo
[Lista de cuestiones donde hay debate académico no resuelto]

### Huecos declarados
[Lista de lo que el documento NO responde, con razón]

### Versiones
- v1.0: [fecha] — primera publicación.
- v1.1: [fecha] — actualización por [razón].
```

### 5. Pie del documento — Preguntas abiertas e invitación

```markdown
## Preguntas abiertas

1. [pregunta de investigación que el documento abre]
2. [pregunta que requiere fuentes adicionales]
3. [pregunta sobre la que hay debate no resuelto]

## Invitación a la lectura crítica

Este documento aplica la metodología book-historical-rigor para la presentación de información extraída de libros. Las afirmaciones son verificables consultando las fuentes citadas. Las contradicciones, huecos y debates están documentados explícitamente. Las correcciones, refinamientos y referencias adicionales son bienvenidas.
```

## Lista de control antes de publicar el documento

Bloque por bloque:
- [ ] **Cada afirmación tiene atribución de fuente.**
- [ ] **Cada afirmación tiene marcador de nivel de evidencia.**
- [ ] **Las contradicciones entre fuentes están documentadas, no promediadas.**
- [ ] **Los pioneros del campo están balanceados con sus refutadores/matizadores.**
- [ ] **Las "tradiciones" están categorizadas (supervivencia / reconstrucción / invención).**
- [ ] **Los cambios culturales tienen cadenas causales económicas concretas.**
- [ ] **Los silencios archivísticos están nombrados.**
- [ ] **Los archivos paralelos se consultaron cuando una fuente parecía única.**

Documento como un todo:
- [ ] **El método (cronológico vs. retrospectivo) está declarado en la apertura.**
- [ ] **El alcance está delimitado explícitamente.**
- [ ] **Los huecos están listados en sección dedicada.**
- [ ] **Las preguntas abiertas invitan a investigación adicional.**
- [ ] **No hay frases-trampa ("se sabe que", "todo el mundo acepta", etc.) sin verificar.**
- [ ] **La lista de fuentes es completa y verificable.**

## Ejemplo estructural — para un capítulo de un sitio web cultural

```markdown
# El nacimiento del vals criollo limeño (1900-1920)

> Esta sección rastrea el surgimiento del vals criollo como género dominante de las clases obreras limeñas a inicios del siglo XX. Se basa principalmente en Gérard Borras (*Lima, el vals y la canción criolla 1900-1936*, IFEA/IDE-PUCP 2012), Raúl R. Romero (Cap V de *La música en el Perú*, 2007), y Stephen Stein ("El vals criollo y los valores de la clase trabajadora en la Lima de comienzos del siglo XX", 1982). NO cubre el periodo tardo-virreinal del vals; ese material está en la sección anterior. NO entra en el debate sobre el origen exacto del vals europeo; eso es materia musicológica distinta.

## El vals europeo en Lima — antecedentes (1840-1900)

[Bloque-presentación]

## La "Guardia Vieja" (1900-1920)

**Afirmación**: A inicios del s. XX, el vals criollo se consolidó como el género popular dominante de las clases obreras limeñas, con un repertorio diferenciado del vals europeo aristocrático que lo precedió.

**Fuente principal**: César Santa Cruz, *El waltz y el vals criollo*, INC, 1977.

**Triangulación**:
- Confirma: Basadre, *Historia de la República del Perú*, 1968.
- Confirma con análisis textual: Stein 1982.
- Documenta materialmente: las grabaciones de Eduardo Montes y César Augusto Manrique en Nueva York, 1911 — 182 piezas en 91 discos en la Columbia Phonograph; según Basadre, "la primera recopilación de la música popular costeña en el siglo XX" (Romero V, p. 258).

**Nivel de evidencia**: Evidencia directa (las grabaciones se conservan) + inferencia razonable (la interpretación de "vals como género obrero" es consensual en el campo).

[Continuar con bloques siguientes]

## Las transformaciones de la radio y el disco (años '20)

[Bloque con cadena causal: tango argentino + ranchera + fox-trot por radio → reducción de estrofas + cambio instrumental → Pinglo como bisagra]

## Pinglo y la generación crítica (1930s)

[Bloque-presentación]

## Por qué decae el vals criollo después (declaración explícita)

**Afirmación**: La hipótesis de Stein (1982) sostiene que el vals criollo decae cuando deja de simbolizar las aspiraciones de su clase social originaria (los obreros limeños), no por moda generacional.

**Fuente principal**: Stephen Stein, "El vals criollo y los valores de la clase trabajadora...", 1982.

**Nivel de evidencia**: Hipótesis interpretativa razonable. **NO** es evidencia directa — es lectura sociológica del repertorio.

**Estado del debate**: Romero (Cap V) presenta la hipótesis como sugerente pero requiere verificación. Otras lecturas (no cubiertas aquí) atribuyen la decadencia a la migración andina y al cambio del público limeño.

[Cierre del capítulo]

## Fuentes y método

### Fuentes principales
1. Borras, Gérard (2012). *Lima, el vals y la canción criolla (1900-1936)*. IFEA / IDE-PUCP.
2. Romero, Raúl R. (2007). "La música tradicional y popular", en Bolaños et al., *La música en el Perú*, Fondo Editorial Filarmonía.
3. Santa Cruz, César (1977). *El waltz y el vals criollo*. INC.
4. Stein, Stephen (1982). "El vals criollo y los valores de la clase trabajadora en la Lima de comienzos del siglo XX". *Socialismo y Participación* 17: 43-50.

### Archivos paralelos consultados
- Discografía de Eduardo Montes y César Augusto Manrique (Columbia Phonograph, 1911) — referencias en Basadre.
- Cancionero de Lima (década 1910) — citado en Romero.

### Debates abiertos
- Causa precisa de la decadencia del vals post-1950 (Stein vs. otras hipótesis migratorias).
- Identificación del compositor criollo que reconstruyó el festejo en los '40 (Vásquez 1982 lo menciona sin nombrar).

### Huecos declarados
- Repertorio de mujeres compositoras del vals criollo Guardia Vieja (subrepresentado en las fuentes disponibles).
- Cadena precisa de transmisión del vals criollo a barrios populares específicos de Lima.

## Preguntas abiertas
1. ¿Existió un repertorio femenino del vals Guardia Vieja que el archivo no recoge?
2. ¿Cuál es la cadena causal precisa entre la migración andina y la transformación del vals criollo post-1950?
3. ¿Quién fue el "conocido compositor criollo" que reconstruyó el festejo en los '40?
```

Este modelo escala a cualquier capítulo de un proyecto cultural-web, ensayo académico, o documento técnico que se sostenga sobre literatura especializada.
