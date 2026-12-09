# Finanzas

Aplicación web de finanzas personales para registrar ingresos y gastos, controlar suscripciones, seguir una cartera de fondos y planificar viajes, pensada sobre todo para el móvil.

**[▶ Ver demo](https://luismaarmol.github.io/finanzas-app/)**

> **Todos los datos son ficticios.** Los movimientos, saldos, fondos, suscripciones y viajes de la demo son inventados.

## Capturas

| Inicio | Movimientos | Análisis |
|---|---|---|
| ![Inicio con el patrimonio neto, los saldos por cuenta y el resumen del mes y de la semana](docs/resumen.png) | ![Lista de movimientos con filtros y totales de ingresos, gastos y balance](docs/movimientos.png) | ![Análisis del mes con gasto por día, por categoría y por día de la semana](docs/analisis.png) |

## Funciones principales

- **Movimientos**: ingresos, gastos, traspasos entre cuentas (banco, efectivo, bróker y plan de pensiones), con categorías, notas y filtros por fecha, importe, cuenta, categoría o viaje.
- **Inicio**: patrimonio neto, saldos por cuenta, resumen del mes y de la semana, y próximos cargos.
- **Suscripciones y recibos**: se registran solos en su fecha, con coste anual, próximos cargos y calendario.
- **Análisis e informes**: gasto por día, por categoría y por día de la semana, gastos fijos frente a variables, comparativa entre meses, tasa de ahorro e informe mensual.
- **Cartera de inversión**: fondos y ETF, aportaciones, planes periódicos automáticos, evolución, rentabilidad (TIR), diversificación por país, región y sector, y proyección a interés compuesto.
- **Viajes**: presupuesto, gastos en otra moneda, gastos compartidos, checklist, modo viaje que asigna los gastos solos y resumen en PDF.
- **Asistente con IA** (dentro de Claude): responde preguntas sobre tus datos y genera consejos personalizados.
- **Seguridad de los datos**: historial de cambios con deshacer, copias de seguridad, botón para ocultar cifras y exportación a Excel, CSV, PDF y JSON.

## Tecnologías

- HTML, CSS y JavaScript sin frameworks ni proceso de build, en un solo archivo (`index.html`).
- [Chart.js](https://www.chartjs.org/) para los gráficos, [SheetJS](https://sheetjs.com/) para Excel y [jsPDF](https://github.com/parallax/jsPDF) para PDF.
- `localStorage` para guardar los datos en el navegador; dentro de Claude, la base de datos del artefacto y el modelo de IA para el asistente.
- Instalable en el móvil (manifest e iconos de app), con modo oscuro y adaptada a móvil y escritorio.
- Publicada con GitHub Pages.

## Cómo lo construí

**Desarrollo asistido por IA.** La app la construí con **Claude** y **Claude Code**: yo definía qué necesitaba para llevar mis finanzas y revisaba cada cambio; la IA proponía un plan, escribía el código y lo probaba. Cada mejora se hizo en su propia rama y no entraba en `main` hasta que yo la había probado.

**Decisiones de diseño**
- **Un solo archivo y sin dependencias de build**, para que cualquiera pueda abrirla, entenderla y publicarla en minutos.
- **Dos modos de almacenamiento con la misma interfaz**: dentro de Claude usa la base de datos del artefacto; fuera, el navegador. Así la misma app sirve como herramienta personal y como demo pública.
- **Automático lo que se repite**: recibos, suscripciones y aportaciones periódicas se registran solos, para que solo haya que apuntar el gasto del día a día.
- **Demo que no caduca**: los datos de ejemplo se generan una vez y, al cargarlos, las fechas se adelantan por meses completos, de modo que siempre terminan cerca de hoy y la nómina, el alquiler y los recibos siguen cayendo en su día.
- **Privacidad**: botón para ocultar cifras y ningún dato sale del navegador fuera de Claude.

**Qué aprendí**
- Escribir buenos requisitos y revisar planes antes de programar ahorra más tiempo que corregir después.
- Probar en varios navegadores (Chrome y Safari) y recargar después de cada cambio para comprobar que de verdad se guarda todo, no solo que se ve bien.
- Cuidar los límites del almacenamiento del navegador: un error que no avisa puede hacer perder datos sin que nadie se dé cuenta.

## Demo (detalles técnicos)

Fuera de Claude, si el navegador no tiene datos guardados, la app carga `demo/datos-demo.json` (unos 3 años de datos ficticios, con las fechas adelantadas hasta hoy) y muestra el aviso "Demo con datos ficticios". Los recibos y aportaciones que falten hasta hoy los completa la propia app. El botón "Empezar de cero" lo borra todo tras pedir confirmación, y la demo no vuelve a cargarse. Dentro de Claude la app no carga la demo y guarda en la base de datos del artefacto.

Para probarla en local hace falta un servidor, porque con `file://` el navegador no deja leer el JSON:

```sh
python3 -m http.server
# y abrir http://localhost:8000
```
