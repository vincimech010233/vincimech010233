# Contribuciones Open Source

[Volver al portfolio](../README.es.md) · [Back to portfolio in English](README.md)

Esta página reúne trabajo aceptado en proyectos mantenidos por otras personas. Separa las PR fusionadas de las issues aceptadas por sus mantenedores; aceptar un informe no implica que ya exista una versión publicada con el arreglo.

## Contribuciones fusionadas

### IRONSIGHT — posiciones estables de los marcadores de ataques

[Repositorio](https://github.com/NoblerWorks-HQ/IRONSIGHT) · [Pull request #41](https://github.com/NoblerWorks-HQ/IRONSIGHT/pull/41) · [Commit `1aac056`](https://github.com/NoblerWorks-HQ/IRONSIGHT/commit/1aac056) · [Issue relacionada #8](https://github.com/NoblerWorks-HQ/IRONSIGHT/issues/8)

- Eliminé las variaciones aleatorias de coordenadas para mantener cada marcador en la ubicación configurada, y añadí etiquetas que indican que las referencias son aproximadas.
- La persona mantenedora rebasó e integró manualmente la contribución en `main`, conservando la autoría original y las llamadas existentes de escape (`esc()`) en los popups.
- **Estado:** fusionada en `main`; el pull request está cerrado.

### Microsoft OpenTelemetry Python — corrección de recopilación predeterminada de logs

[Pull request #288](https://github.com/microsoft/opentelemetry-distro-python/pull/288) · [Repositorio original](https://github.com/microsoft/opentelemetry-distro-python)

- Corregí la recopilación predeterminada de logs de Python al asociar el handler de OpenTelemetry al logger raíz cuando el nombre se omite, es vacío o es `None`, manteniendo la protección contra handlers duplicados y el comportamiento de los loggers con nombre.
- Incorporé y reorganicé 23 casos de regresión en las suites existentes, incluidos niveles, propagación, configuración repetida y desactivación de logs.
- Añadí cobertura de integración simultánea de Azure Monitor y OTLP, comprobando un solo `LoggingHandler` y `LoggerProvider` con ambos procesadores/exportadores.
- Incorporé las observaciones del mantenimiento sobre ubicación de las pruebas y documentación concisa. La PR fue aprobada y fusionada en `main` el 16-10-2026.

**Evidencia:** [PR fusionada, cambios y revisiones](https://github.com/microsoft/opentelemetry-distro-python/pull/288)

### PlasmaPy — orientación sobre unidades y partículas en `AGENTS.md`

[Pull request #3388](https://github.com/PlasmaPy/PlasmaPy/pull/3388) · [Repositorio original](https://github.com/PlasmaPy/PlasmaPy)

- Abordé el [issue #3285](https://github.com/PlasmaPy/PlasmaPy/issues/3285), que solicitaba orientación breve sobre `astropy.units` y `plasmapy.particles` para `AGENTS.md`, incluidas las entradas de temperatura expresadas en eV y los decoradores `@particle_input` y `@validate_quantities`.
- Amplié `AGENTS.md` con orientación sobre cantidades con unidades y conversiones; la equivalencia temperatura-energía para argumentos de temperatura que admiten unidades de energía como eV; y el uso de `Particle`, `CustomParticle`, `ParticleList`, `ParticleLike` / `ParticleListLike`, `@particle_input` y `@validate_quantities`.
- Añadí una entrada al changelog y el alias de contribuidor en `CITATION.cff`. El PR modificó únicamente `AGENTS.md`, `CITATION.cff` y `changelog/3388.internal.rst`; su alcance es la guía del repositorio y los metadatos de contribución, sin cambios al código de ejecución de PlasmaPy.
- La persona mantenedora aprobó el PR y sugirió un ajuste menor de redacción antes de fusionarlo. Se incorporó a `main` de upstream el 2026-10-05.

**Evidencia (VERIFIED):** [diff del PR](https://github.com/PlasmaPy/PlasmaPy/pull/3388/files) · [commit de merge](https://github.com/PlasmaPy/PlasmaPy/commit/5990ca662b6aab57ff1dfd62bdc4256ec13ec63c) · [issue que motivó el cambio](https://github.com/PlasmaPy/PlasmaPy/issues/3285)

### Axiomize Quantum Skills 2.0 — cobertura de regresión del oráculo numérico

[Pull request #11](https://github.com/Furox-Art/axiomize-quantum-skills-2.0/pull/11) · [Repositorio original](https://github.com/Furox-Art/axiomize-quantum-skills-2.0)

- Añadí cobertura de regresión para alternativas de palabras clave del oráculo numérico separadas por `|`.
- Cubrí alternativas válidas como `temperature rise: 50 K` y `dT 50 K`.
- Añadí pruebas negativas para valores fuera de tolerancia y para informes sin ninguna alternativa de palabra clave coincidente.
- Dejé intacta la lógica de producción y validé la contribución con 4 pruebas específicas superadas y la suite completa: 406 superadas, 8 omitidas.
- La contribución se fusionó en la rama `main` del proyecto original. La persona mantenedora confirmó explícitamente que estos casos eran la cobertura de regresión que necesitaba el grader y agradeció la contribución.

**Evidencia:** la implementación, las pruebas, los resultados de validación, el estado de fusión y la respuesta de la persona mantenedora están disponibles en el pull request fusionado.

### StockVeda — corrección de exposición de errores de API

[Pull request #74](https://github.com/CRS5226/StockVeda/pull/74) · [Repositorio original](https://github.com/CRS5226/StockVeda)

- Sustituí los detalles de excepciones internas inesperadas en las respuestas de la API por mensajes genéricos y mantuve las trazas completas en los registros del servidor.
- Conservé los mensajes descriptivos de validación de entradas y los códigos HTTP existentes.
- Añadí pruebas de regresión para comprobar las respuestas de la API y los registros del servidor en los controladores backend afectados.
- Verificación: 26 pruebas del backend superadas, compilación de Python y `git diff --check`.
- La contribución se fusionó en la rama `master` del proyecto original. La persona mantenedora confirmó que el cambio cerró dos alertas de CodeQL por exposición de trazas.

**Evidencia:** la implementación, las pruebas, las comprobaciones de CI y la respuesta de la persona mantenedora están en el pull request fusionado. Esta contribución documenta una corrección de seguridad acotada; no afirma que se haya realizado una auditoría completa de StockVeda.

## Issues aceptadas — correcciones incorporadas

### Qibo — orden de las bases de medida de Pauli

[Issue #2146](https://github.com/qiboteam/qibo/issues/2146) · [PR de corrección #2151](https://github.com/qiboteam/qibo/pull/2151)

- Informé de que las expectativas simbólicas calculadas mediante muestras podían asociar las bases de Pauli a qubits equivocados cuando los factores aparecían fuera de orden.
- El mantenedor cerró la issue como completada mediante la PR fusionada el 25-11-2026.

### Ejemplos de plugins de Penpot — compilación con la plantilla inicial

[Issue #10](https://github.com/penpot/penpot-plugins-samples/issues/10) · [PR de corrección #11](https://github.com/penpot/penpot-plugins-samples/pull/11)

- Reproduje errores de tipos que impedían compilar los ejemplos `components-library` y `create-interactive-prototype` con la plantilla inicial.
- El mantenedor vinculó la PR de corrección y cerró la issue mediante el [commit `15200230`](https://github.com/penpot/penpot-plugins-samples/commit/15200230ec0072079d3a1bdf44c37c33190f958b) el 23-11-2026.

### PeerTube — documentación del comando de subida

[Issue #7877](https://github.com/Chocobozzz/PeerTube/issues/7877) · [Commit de corrección](https://github.com/Chocobozzz/PeerTube/commit/5a30488ddd469d5d72491c5569385f53bd6bb3bc)

- Informé de que `peertube-cli upload` rechazaba la ruta posicional mostrada en la guía e indiqué el uso de `--file`.
- El responsable del proyecto marcó el informe como fallo confirmado y lo cerró como corregido el 20-11-2026.

## Issues aceptadas — seguimiento pendiente

### Decidim — versión de PostgreSQL en la guía para Ubuntu

[Issue #18158](https://github.com/decidim/decidim/issues/18158) · [Seguimiento del mantenedor #18176](https://github.com/decidim/decidim/issues/18176)

- Informé de que la guía para Ubuntu 24.04 selecciona PostgreSQL 16 aunque el requisito documentado es 17.4 o superior.
- El mantenedor cerró el informe a favor del seguimiento #18176. Este continúa abierto; no afirmo que exista un arreglo.

### pyRiemann — normalización por determinante a escala EEG

[Issue #516](https://github.com/pyRiemann/pyRiemann/issues/516) · [Respuesta de un miembro del proyecto](https://github.com/pyRiemann/pyRiemann/issues/516#issuecomment-7138443797)

- Reproduje el redondeo a cero del determinante en matrices de covarianza invertibles de pequeña escala y propuse usar `slogdet`.
- Un miembro del proyecto aprobó el enfoque y pidió una prueba de equivalencia. La issue sigue abierta; la implementación está pendiente.
