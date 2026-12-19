# Despertador de Adopción Responsable

La web [adopcion-responsable.onrender.com](https://adopcion-responsable.onrender.com) está en el plan gratis de Render, que la duerme si nadie entra en 15 minutos. Este repositorio la visita cada 10 minutos con GitHub Actions para que siempre esté despierta.

- No guarda claves ni datos: solo abre una dirección pública (`/health/ready`).
- Una vez al mes anota la fecha en `ultimo-mes.txt`, porque GitHub pausa las tareas programadas de repositorios sin cambios en 60 días.
- Para apagarlo: pestaña **Actions** → «Despertar la web» → **Disable workflow**.
