# Observaciones del microservicio Murcia

## 2026-12-28 — Publicación selectiva de indicadores de salud

Se implanta la **publicación selectiva por indicador**: un indicador solo se publica cuando su definición, numerador, denominador, ámbito, fuente y contraste documental están completados y la validación humana lo marca como `validado`. **Que un valor coincida con la API (`coincide_api`) no equivale a indicador validado.**

Estado en esta fecha:

- **Publicados (4):**
  - `4050` · Personal médico en atención especializada por 1.000 habitantes: **2,13** (SIAE 2024, tabla 3.6; pendiente de documentar la fuente del denominador poblacional).
  - `4070` · Personal de enfermería en atención especializada por 1.000 habitantes: **3,74** (SIAE 2024, tabla 3.6; pendiente de documentar la fuente del denominador poblacional).
  - `4080` · Personal de enfermería en atención primaria por 1.000 personas asignadas: **0,63** (SIAP 2025; 998 plazas / 1.584.371 personas asignadas; se trata de plazas/puestos, no de personas).
  - `8100` · Pacientes en espera de primera consulta en atención especializada por 1.000 habitantes: **70,53** (SISLE-SNS, diciembre 2025; población de Tarjeta Sanitaria a la fecha de corte).
- **No publicados (7):**
  - `5050`: diferencia 111,30 / 111,34 y definición de «ingresos» pendiente.
  - `4060`: discrepancia de numerador (1.272 plazas frente a 1.280 implícitos en el API).
  - `5000`: cálculo y numerador exacto pendientes.
  - `8290`: diferencia 89 / 89,33 por redondeo de la fuente.
  - `8530`: diferencia 81,9 / 81,93 y equivalencia «60 días» / «2 meses» pendiente.
  - `8520`: valor autonómico no localizado en la tabla publicada.
  - `6030`: comparabilidad y procedencia del denominador «habitante protegido» pendientes.

Los indicadores publicados se incorporan a `salud.html`, `datos.html`, `fuentes.html` y a los ficheros abiertos `datos/indicadores.json`, `datos/indicadores.csv` y sus descargas individuales. **Los siete indicadores pendientes no se muestran ni se exportan.** El contador de datos abiertos pasa de 15 a 19 indicadores validados.

Fuentes documentales utilizadas: SIAE 2024, SIAP 2025 y SISLE-SNS (diciembre 2025). Las referencias `urlOrigen` de INCLASNS para varios códigos estaban obsoletas o devolvían 404, por lo que se localizaron las fuentes oficiales vigentes. No se reconstruyeron definiciones ni equivalencias por intuición.

Criterio permanente: **ningún indicador se publica por coincidir con la API; se publica cuando su trazabilidad documental y su definición son verificables.**
