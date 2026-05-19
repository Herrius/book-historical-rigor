# Protocolo 1 — Triangulación de fuentes

## Origen del protocolo

César Bolaños en *La música en el antiguo Perú* (Cap I de *La música en el Perú*, Bolaños et al. 2007) formaliza el método arqueomusicológico sobre tres ejes obligatorios. Ninguno solo basta. Las contradicciones entre ejes son información.

## El triángulo

```
        OBJETOS MATERIALES
       (lo que se conserva)
              /\
             /  \
            /    \
           /      \
 ICONOGRAFÍA      CRÓNICAS / TESTIMONIOS
(documento de    (interpretadas siempre
 contexto social) en contraste, no por separado)
```

## Mapeo a otros campos

| Campo | Eje 1: Objetos | Eje 2: Iconografía/Documentos | Eje 3: Testimonios |
|-------|----------------|-------------------------------|---------------------|
| Etnomusicología | Instrumentos, partituras, grabaciones | Cerámica, pintura, fotografía de campo | Cronistas, ancianos, recopiladores |
| Cibersec forense | Artefactos del disco, dumps de memoria | Logs, capturas de red, telemetría | Entrevistas a usuarios y admins |
| Historia de proyectos open source | Código fuente, commits, releases | Issues, PRs, blog posts | Entrevistas a contribuyentes, mailing lists |
| Reconstrucción de incidentes | Logs, archivos modificados, evidencia técnica | Documentación interna, tickets | Testimonios de involucrados (contrastados) |
| Historia de productos | Versiones archivadas, screenshots WaybackMachine | Marketing, docs técnicas, papers | Entrevistas a fundadores, primeros usuarios |
| Etnografía digital | Posts, archivos, herramientas usadas | Capturas de pantalla, perfiles | Entrevistas a participantes |

## Regla operativa

Para cada afirmación importante en la presentación:

1. **Identificar los tres ejes equivalentes** en tu campo.
2. **Localizar al menos una fuente independiente en cada eje**.
3. Si solo hay UNO, marcar la afirmación como **hipótesis basada en fuente única**.
4. Si hay DOS, marcar como **inferencia razonable**.
5. Si hay TRES y concuerdan, marcar como **evidencia triangulada**.
6. Si hay TRES y contradicen, **documentar la contradicción**.

## Caso fundador

**Afirmación**: "La música andina prehispánica usaba escalas pentafónicas."

- **Eje 1 (objetos)**: Antaras prehispánicas medidas → Sas (1936) encontró semitonos y cuartos de tono en 28 antaras nazca; solo 10 cabían en notación pentafónica.
- **Eje 2 (iconografía)**: Textiles Wari muestran ejecutantes en pares — confirma uso instrumental pero NO confirma la escala.
- **Eje 3 (crónicas)**: Garcilaso menciona "consonancias de quintas" entre tocadores de cañutos.

**Lectura triangulada**: NO se puede afirmar que la música prehispánica fuera "universalmente pentafónica". Los tres ejes muestran un sistema más complejo. La afirmación pentafónica de Castro (1898), Alviña (1909) y D'Harcourt (1925) era **una simplificación basada en fuente única (Eje 1 con muestra pequeña)**.

## Anti-patrón a evitar

**Una sola fuente exhaustiva NO sustituye tres fuentes parciales.** Aunque un libro sea muy completo y cite muchas otras fuentes, sigue siendo **una fuente** epistemológicamente. Buscar la fuente independiente, no la fuente derivada.

## Cómo declarar el resultado al lector

Si la triangulación funciona:
> "Tanto los instrumentos arqueológicos como los textiles iconográficos y los cronistas confirman que..."

Si solo hay dos ejes:
> "Los textiles y los cronistas coinciden en que [X]; no se conservan objetos que lo verifiquen materialmente."

Si solo hay uno:
> "[Autor, año] sostiene que [X] basándose en [un solo eje de evidencia]. No hay fuentes independientes que lo confirmen."

Si los ejes contradicen:
> "[Eje 1] indica X; [Eje 2] sugiere Y. La diferencia probablemente refleja [Z]."
