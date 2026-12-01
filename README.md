# LabIA

Clasificación de la complejidad labial (LCC) con la técnica para cada grado y la proporción labial medida sobre una foto de los labios. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/labia/

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24596668.svg)](https://doi.org/10.5281/zenodo.24596668)

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

- **Aplica la Lip Complexity Classification (LCC)** (Caride Miana, 2026; doi:10.2147/CCID.S634221). Tiene cinco dominios: volumen relativo (LFS 1–5), forma y simetría, envejecimiento perioral, calidad del tejido y tratamientos previos. El grado final (I, II o III) es el del dominio más complejo; mientras falten dominios, el grado es provisional.
- **Muestra la técnica a utilizar en cuanto sale el grado.** Es lo primero del resultado: la aproximación del artículo para el grado I (volumización preservadora), II (restauración estructural) o III (rehabilitación perioral multicapa), resumida en pasos y sin volúmenes. Debajo, la estrategia de las tablas 1 y 3.
- **Foto solo de los labios, para la proporción.** Con cinco clics (las dos comisuras, Ls, stomion y Li) el código calcula la altura del labio superior y del inferior, en perpendicular a la línea entre comisuras, y su proporción (1:x y reparto en %). No hace falta calibrar: la proporción no depende de la escala. La foto es opcional: sin ella se puede clasificar igual.
- **Escalas descriptivas de apoyo.** El profesional decide cada grado en: volumen superior e inferior (1–5), tubérculos (LCT; Harris et al., 2023), envejecimiento por forma y superficie (Penna et al., 2015), morfotipos, comisuras (Jeong) y labio en M.
- **No impone un ideal.** La proporción del paciente se compara con 1:1, 1:1,6 y 1:2, cada una con su estudio.
- **Compara antes y después** entre visitas del mismo código: grado LCC, dominios, escalas y proporción. Marca como relevante un cambio de 1 grado o más en volumen (umbral validado para la escala de Allergan) y registra el GAIS.
- **Concordancia entre evaluadores.** La experta prepara un set de casos, cada persona lo clasifica y la app calcula, también para los dominios y el grado final de la LCC, el kappa de Cohen (ponderado en las escalas ordinales) frente a la referencia y el de Fleiss del grupo.
- **Recuerda la seguridad vascular** con datos publicados de profundidad de las arterias labiales.
- **Descargas:** informe en Word (con la técnica del grado), foto con puntos en PNG, CSV de todas las visitas (una fila por visita, útil para investigar) y JSON de la visita.
- **Ejemplo sin clave ni foto:** unos labios sintéticos en dos visitas (basal y seguimiento).

## Cómo se usa la IA

La IA es opcional y funciona con la propia clave de OpenAI, Google Gemini o Anthropic Claude. La clave se guarda solo en el navegador y no hace falta servidor.

- **Segunda opinión.** Recibe la foto de los labios y solo puede responder con los valores de cada escala: el código descarta cualquier otro valor. El profesional ve en qué coincide y decide.
- **Borrador del informe.** Recibe solo el resumen numérico (proporción y grados), sin foto ni código del paciente. El código elimina las frases con volúmenes o dosis y avisa de las cifras que no están en los datos.
- **Lo que la IA no hace:** no mide nada. La proporción la calcula el código.

## Privacidad

- **Foto solo de los labios:** al no mostrar la cara, el paciente no es identificable, lo que facilita el consentimiento.
- **En el navegador (IndexedDB):** fotos, puntos, visitas y sets de concordancia.
- **Hacia el proveedor de IA:** solo lo que se pide, siempre tras un aviso que muestra la muestra exacta (incluida la imagen). Nunca sale el código del paciente.
- **Identificación:** las visitas se identifican con un código, no con el nombre.
- **Al exportar a JSON** se pregunta si se incluye la foto.
- **Política de seguridad (CSP):** la página solo se conecta con los proveedores de IA.

## Límites

- **No es un dispositivo médico.** No diagnostica. La técnica y la orientación que muestra son las publicadas para cada grado de la LCC, un marco conceptual que su autora presenta como ilustrativo y aún sin validar. No indica volúmenes ni dosis: se individualizan según la anatomía, el tejido y los objetivos del paciente.
- **La proporción depende de la foto:** labios relajados, cámara frontal y a la altura de la boca. Revisa cada punto. No mide en milímetros ni calcula volúmenes.
- **Los grados de volumen usan descriptores propios,** no las fotografías de las escalas validadas (Allergan LFS, MLFAS). Para un ensayo, usa la escala oficial. FACE-Q requiere licencia: la app solo guarda la puntuación.
- **La evidencia de las escalas es desigual.** La de Jeong no publica fiabilidad, la de labio en M es una serie de 9 casos y la de morfotipos declara su utilidad clínica hipotética. La app lo muestra junto a cada escala.
- **No se probó con claves reales** de los proveedores de IA: el flujo se probó con respuestas simuladas.
- **Investigación:** la app produce datos (CSV, concordancia), no evidencia publicable. Un estudio necesita aprobación del comité de ética, consentimiento informado y cumplimiento del RGPD.

## Novedades de la versión 3.0

A propuesta de la Dra. Caride: se quitan la foto de la cara completa, la detección automática y la calibración. La foto es solo de los labios y sirve para la proporción superior:inferior. El resultado empieza por la técnica a utilizar para el grado.

## Referencias principales

Caride Miana 2026 (doi:10.2147/CCID.S634221) · Müller et al. 2025 (doi:10.1093/asj/sjae149) · Harris et al. 2023 (doi:10.1093/asjof/ojad007) · Penna et al. 2015 (doi:10.1007/s00266-014-0415-2) · Vespasiani et al. 2026 (doi:10.3390/surgeries7010035) · Jeong et al. 2020 (doi:10.1097/GOX.0000000000002608) · Moctezuma 2025 (doi:10.1111/jocd.70239) · Werschler et al. 2015 (doi:10.1093/asj/sju025) · Cotofana et al. 2020 (doi:10.1093/asj/sjaa137) · Trzeciak et al. 2026 (doi:10.1093/asj/sjaf192) · Rüfer et al. 2005 (doi:10.1097/01.ico.0000148312.01805.53). La lista completa está en la sección «Evidencia» de la app.

## Pruebas

`node tests/nucleo_test.js` comprueba la lógica pura: proporción frente a labios sintéticos de parámetros conocidos, invariancia a la rotación y la escala, grado LCC, técnica de los tres grados (en los tres idiomas y sin volúmenes), kappa de Cohen y kappa de Fleiss.

`python3 tests/labia_test.py` comprueba la interfaz con IA simulada: los cinco clics sobre el lienzo, la clasificación, la técnica en el resultado, el flujo sin foto, los idiomas, las descargas (Word sin red), la concordancia y la vista en móvil.

## Autoría

Elena Caride Miana (Dra. Caride Medicina Estética & Antiaging) y Fernando Borrás Rocher (Universidad Miguel Hernández de Elche).


ORCID: Elena Caride Miana [0000-0002-7620-4857](https://orcid.org/0000-0002-7620-4857) · Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Cómo citar

Caride Miana, E. y Borrás Rocher, F. (2026). *LabIA* (v3.0.0) [Software]. DOI: [10.5281/zenodo.24596668](https://doi.org/10.5281/zenodo.24596668)

## Licencia

MIT. Véase [LICENSE](LICENSE).
