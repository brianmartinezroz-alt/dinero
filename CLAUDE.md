# Dinero — reglas para Claude

App personal de gastos de Brian Martínez para iPhone, por sobres.

## Piezas
- `index.html` + `sw.js` + `manifest.json`: app web instalable en GitHub Pages (desde `main`, sin build).
- `Widget-Dinero.js`: widget de Scriptable (script "Budget"); Brian lo copia a mano en su iPhone.
- `Dinero-Datos.gs`: Apps Script con la hoja de Google como almacén; Brian lo pega y despliega en script.google.com.

## Reglas
- Registrar un gasto: máximo dos toques. Botón de voz grande al centro; capturar por voz sin gastar IA.
- La IA (Claude Haiku) solo para preguntas; lleva la cuenta de lo que cobra.
- Tonos azules y crema. Cantidades siempre en pesos.
- No escribir llaves ni datos bancarios en este repo (es público).
- Español de México; pasos numerados y completos.
