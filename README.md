# Mashup Match 2.1
Reemplazá index.html, styles.css y app.js en el repositorio. Agregá detector.js y detector-worker.js al mismo directorio. Conservá config.js, support-config.js y donations.js. No hay migración SQL ni cambios en el administrador privado.

La fecha indica la incorporación más reciente (created_at), en horario de Uruguay; no registra ediciones o eliminaciones como eventos independientes. Se recalcula al cargar el catálogo. El detector público no modifica datos; permite copiar tono/Camelot o buscar canciones compatibles. Analiza localmente mediante FFT y perfiles cromáticos, no usa el modelo neuronal de BPMKeys. No ofrece BPM ni confianza calibrada. Límite 150 MB y 10 minutos centrales. Formatos según el navegador. Probá con canciones conocidas antes de usar sus resultados como datos definitivos.

Verificación: sintaxis JavaScript y prueba sintética del motor; no se ha probado con la instancia real de Supabase ni en un navegador conectado.
