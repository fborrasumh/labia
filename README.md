# LabIA

Clasificación labial multiaxial con medición sobre foto. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/labia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24596668.svg)](https://doi.org/10.5281/zenodo.24596668)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- **Aplica la Lip Complexity Classification (LCC)** (Caride Miana, 2026; doi:10.2147/CCID.S634221). Tiene cinco dominios: volumen relativo (LFS 1–5), forma y simetría, envejecimiento perioral, calidad del tejido y tratamientos previos. El grado final (I, II o III) es el del dominio más complejo, y la app indica qué dominio lo determina. Mientras falten dominios por valorar, el grado se marca como provisional. Las medidas de la foto y las escalas descriptivas se muestran como apoyo de cada dominio, sin convertirlas en grado. Para cada grado se muestra la orientación de las tablas 1 y 3 del artículo (objetivo, enfoque, localización, perfil de producto, plano y técnica), sin volúmenes y marcada como propuesta ilustrativa sin validar.
- **Mide sobre una foto frontal.** Los puntos anatómicos (pupilas, subnasal, arco de Cupido, Ls, stomions, comisuras, Li, mentón) se detectan automáticamente en el navegador con MediaPipe Face Mesh o se colocan a mano. Todos se pueden arrastrar, mover con el teclado y revisar.
- **Calibra** con una regla en la foto, con el diámetro del iris (11,71 mm de media) o sin calibrar (solo proporciones).
- **Calcula por código, sobre los ejes faciales que definen las pupilas:** alturas del bermellón, razón superior:inferior, filtrum, tercio inferior, ancho de la boca, arco de Cupido, ángulos de comisura y asimetrías. Una cabeza inclinada no altera las medidas.
- **Escalas descriptivas de apoyo.** El profesional decide cada grado en: volumen superior e inferior (1–5), tubérculos (LCT; Harris et al., 2023), envejecimiento por forma y superficie (Penna et al., 2015), morfotipo de envejecimiento (Vespasiani et al., 2026), comisuras (Jeong et al., 2020) y labio en M (Moctezuma, 2025). Las comisuras y el labio en M traen una propuesta calculada a partir de los puntos. Cada escala muestra su evidencia y su fuente con DOI.
- **No impone un ideal.** La razón superior:inferior del paciente se compara con 1:1, 1:1,6 y 1:2, cada una con su estudio.
- **Compara antes y después** entre visitas del mismo código. Marca como relevante un cambio de 1 grado o más en volumen (umbral validado para la escala de Allergan) y registra el GAIS.
- **Concordancia entre evaluadores.** La experta prepara un set de casos, cada persona lo clasifica y la app calcula, también para los dominios y el grado final de la LCC, el kappa de Cohen (ponderado en escalas ordinales) frente a la referencia y el kappa de Fleiss del grupo, con la lista de discrepancias. Incluye una demostración con caras sintéticas.
- **Recuerda la seguridad vascular** con datos publicados de profundidad de las arterias labiales.
- **Descargas:** informe en Word, foto con puntos en PNG, CSV de todas las visitas (una fila por visita, útil para investigar) y JSON de la visita.
- **Ejemplo sin clave ni foto:** una cara sintética en dos visitas (basal y seguimiento).

## Cómo se usa la IA

La IA es opcional y funciona con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador y no hace falta servidor.

- **Segunda opinión.** Recibe un recorte de la boca, sin ojos, y solo puede responder con los valores de cada escala: el código descarta cualquier otro valor. El profesional ve en qué coincide y decide; si adopta una propuesta, queda registrado su origen.
- **Borrador del informe.** Recibe solo el resumen numérico, sin foto ni código del paciente. El código elimina las frases con volúmenes o dosis y avisa de las cifras que no están en los datos.
- **Lo que la IA no hace:** no mide nada. Todas las medidas las calcula el código.

## Privacidad

- **En el navegador (IndexedDB):** fotos, puntos, visitas y sets de concordancia. La detección automática se ejecuta en el propio navegador; el modelo, de unos 10 MB, se descarga de jsDelivr la primera vez.
- **Hacia el proveedor de IA:** solo lo que se pide, siempre tras un aviso que muestra la muestra exacta (incluida la imagen). Nunca sale el código del paciente.
- **Identificación:** las visitas se identifican con un código, no con el nombre.
- **Al exportar a JSON** se pregunta si se incluye la foto.
- **Política de seguridad (CSP):** la página solo se conecta con los proveedores de IA y con jsDelivr. Permite `unsafe-eval` porque lo necesita el módulo WebAssembly de MediaPipe.

## Límites

- **No es un dispositivo médico.** No diagnostica. La orientación terapéutica que muestra es la publicada para cada grado de la LCC, un marco conceptual que su autora presenta como ilustrativo y educativo, sin validación prospectiva ni estudio de concordancia; no indica volúmenes ni dosis. La concordancia de LabIA permite empezar ese estudio.
- **La detección automática no está validada para medición clínica.** Se probó con una foto de dominio público y con caras sintéticas, no con una serie clínica: revisa cada punto.
- **Los milímetros dependen de la foto y de la calibración.** Influyen la distancia, la lente, la postura y la resolución. La calibración por iris tiene un error típico de alrededor del 4 %, y la app avisa cuando la distancia de calibración tiene pocos píxeles.
- **Los grados de volumen usan descriptores propios,** no las fotografías de las escalas validadas (Allergan LFS, MLFAS). Para un ensayo, usa la escala oficial. FACE-Q requiere licencia: la app solo guarda la puntuación.
- **La evidencia de las escalas es desigual.** La de Jeong no publica fiabilidad, la de labio en M es una serie de 9 casos y la de morfotipos declara su utilidad clínica hipotética. La app lo muestra junto a cada escala.
- **La propuesta de Jeong interpreta a criterio propio** el punto «a ¼ lateral»: lo sitúa a medio camino entre el stomion y la comisura, con una tolerancia del 1 % del ancho y de 2°. El tipo III solo lo decide el clínico.
- **No se probó con claves reales** de los proveedores de IA: el flujo se probó con respuestas simuladas.
- **Investigación:** la app produce datos (CSV, concordancia), no evidencia publicable. Un estudio necesita aprobación del comité de ética, consentimiento informado y cumplimiento del RGPD.

## Referencias principales

Caride Miana 2026 (doi:10.2147/CCID.S634221) · Müller et al. 2025 (doi:10.1093/asj/sjae149) · Harris et al. 2023 (doi:10.1093/asjof/ojad007) · Penna et al. 2015 (doi:10.1007/s00266-014-0415-2) · Vespasiani et al. 2026 (doi:10.3390/surgeries7010035) · Jeong et al. 2020 (doi:10.1097/GOX.0000000000002608) · Moctezuma 2025 (doi:10.1111/jocd.70239) · Werschler et al. 2015 (doi:10.1093/asj/sju025) · Cotofana et al. 2020 (doi:10.1093/asj/sjaa137) · Trzeciak et al. 2026 (doi:10.1093/asj/sjaf192) · Rüfer et al. 2005 (doi:10.1097/01.ico.0000148312.01805.53). La lista completa está en la sección «Evidencia» de la app.

## Pruebas

`node tests/nucleo_test.js` comprueba la lógica pura: medidas frente a una cara sintética de parámetros conocidos, invariancia a la rotación y la escala, Jeong, labio en M, kappa de Cohen y kappa de Fleiss frente a ejemplos de referencia, y determinismo.

`NODE_MODULES=… python3 tests/labia_test.py foto.jpg` comprueba la interfaz con IA simulada, la detección automática servida en local, los idiomas, las descargas, la concordancia y la vista en móvil.

## Autoría

Elena Caride Miana (Dra. Caride Medicina Estética & Antiaging) y Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).


ORCID: Elena Caride Miana [0000-0002-7620-4857](https://orcid.org/0000-0002-7620-4857) · Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Caride Miana, E. y Borrás Rocher, F. (2026). *LabIA* (v2.0.0) [Software]. DOI: [10.5281/zenodo.24596668](https://doi.org/10.5281/zenodo.24596668)

## Licencia

MIT. Véase [LICENSE](LICENSE).
