# Serenidad U

Prototipo académico (MVP) de una plataforma de bienestar emocional para estudiantes universitarios, desarrollado para la materia **Temas Selectos de Computación**.

> ⚠️ **Aviso:** Serenidad U es un prototipo académico. No presta servicios de diagnóstico ni terapia clínica. En caso de crisis, contacta a la **Línea de la Vida (800 911 2000)** o a los servicios de tu campus.

## Demo

👉 https://kevinodinsa.github.io/serenidad-u/

## Funcionalidades

- **Dashboard estudiantil:** score de bienestar, racha, tendencia y últimas entradas.
- **Diario emocional:** registro de emoción, energía, estrés, contextos y texto libre, con análisis de sentimiento simulado.
- **Historial de entradas** con filtro por emoción.
- **Tendencias y métricas:** gráficas de evolución de estrés/energía y distribución de emociones (Chart.js).
- **Alertas inteligentes:** detección de deterioro sostenido y resolución de alertas.
- **Red de apoyo:** simulador del mensaje discreto que recibe un contacto de confianza.
- **Recomendaciones:** respiración guiada 4-7-8 y técnica de anclaje 5-4-3-2-1.
- **Especificación técnica:** propuesta de IA/NLP y arquitectura en Google Cloud.

## Tecnologías

- HTML + JavaScript (sin backend; los datos son de ejemplo y viven solo en la sesión del navegador)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Chart.js](https://www.chartjs.org/)
- [Lucide Icons](https://lucide.dev/)

## Ejecutar localmente

Abre `index.html` directamente en el navegador, o sirve la carpeta con:

```bash
python -m http.server 8000
```

y visita http://localhost:8000.
