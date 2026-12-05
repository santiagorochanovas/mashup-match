# Mashup Match V2.2 — análisis tonal y tempo
Reemplazar index.html, app.js, styles.css, detector.js y detector-worker.js en GitHub. README opcional. Conservar config.js, support-config.js, donations.js, Supabase y Admin Local.

- Estimación local de BPM por autocorrelación de pulsos; ajuste manual y mitad/doble.
- Motor tonal V2.1 más análisis de hasta seis segmentos y combinación de puntuaciones. No es una IA neuronal ni una probabilidad calibrada.
- Tonalidad editable, acorde de referencia, alternativas, coincidencia por segmentos.
- Búsqueda tonal con tolerancia de BPM (±10 por defecto), equivalencias opcionales y orden heurístico por compatibilidad. El porcentaje en tarjetas es el ajuste de tempo hacia la referencia, tomando equivalencias cuando corresponda.
- Se mantiene el contador y la fecha de última incorporación.

MusicalKeyCNN no incluido: no se pudieron obtener y verificar pesos y preprocesamiento en este entorno. No se garantiza mayor precisión que V2.1. Los cambios tonales y BPM se estiman, deben verificarse de oído. El análisis sigue limitado a los diez minutos centrales para archivos largos. No se envía audio a servidores. Pruebas locales de sintaxis y audio sintético; no probado en navegador con Supabase real.
