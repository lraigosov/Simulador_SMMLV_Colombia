# Observatorio del impacto del SMMLV en Colombia

## Simulador interactivo económico, laboral y tributario

[Acceder al simulador interactivo](https://lraigosov.github.io/Simulador_SMMLV_Colombia/)

**Versión:** 3 · **Corte documental:** 11 de diciembre de 2026 · **Moneda:** pesos colombianos (COP)

> **Nota de alcance:** este documento organiza la información suministrada sobre el proyecto. Las cifras, el estado legislativo y los resultados de las pruebas se conservan como datos reportados, no como verificaciones independientes realizadas para esta edición.

## Índice

1. [Objetivo y alcance](#1-objetivo-y-alcance)
2. [Datos base](#2-datos-base)
3. [Escenarios tributarios](#3-escenarios-tributarios)
4. [Arquitectura y distribución](#4-arquitectura-y-distribución)
5. [Módulos funcionales](#5-módulos-funcionales)
6. [Compresión salarial](#6-compresión-salarial)
7. [Microsimulación individual](#7-microsimulación-individual)
8. [Sensibilidad macroeconómica](#8-sensibilidad-macroeconómica)
9. [Validación y limitaciones](#9-validación-y-limitaciones)
10. [Evolución del observatorio](#10-evolución-del-observatorio)
11. [Fuentes institucionales](#11-fuentes-institucionales)

## 1. Objetivo y alcance

Construir un simulador económico y tributario que permita modificar el incremento del salario mínimo mensual legal vigente (SMMLV) y observar sus posibles efectos sobre la población, los hogares, las empresas y el Estado colombiano.

La herramienta distingue tres categorías de resultados:

| Categoría | Alcance | Interpretación |
|---|---|---|
| Impacto directo | Salarios, impuestos, pensiones, costos laborales y obligaciones indexadas | Cálculos determinísticos sujetos a las reglas y supuestos del escenario |
| Impacto indirecto simulado | Inflación, empleo, informalidad, consumo, productividad, crédito y actividad económica | Resultados condicionados a parámetros modificables; no constituyen pronósticos causales |
| Impacto no cuantificable todavía | Indicadores que requieren microdatos o modelos adicionales | No se presentan estimaciones ficticias como resultados observados |

El propósito es facilitar la exploración independiente de escenarios, no recomendar un porcentaje específico de incremento salarial.

## 2. Datos base

### 2.1. Indicadores económicos, laborales y sociales

| Indicador | Valor base reportado | Período | Fuente institucional de referencia |
|---|---:|---|---|
| SMMLV | $1.750.905 | 2026 | Gobierno nacional |
| Auxilio de transporte | $249.095 | 2026 | Gobierno nacional |
| SMMLV + auxilio de transporte | $2.000.000 | 2026 | Cálculo aritmético |
| Inflación anual | 6,62 % | Nov. 2026 | DANE |
| Inflación acumulada | 6,33 % | Ene.–nov. 2026 | DANE |
| Tasa de desempleo | 8,4 % | Oct. 2026 | DANE |
| Informalidad laboral | 54,5 % | Jul.–sep. 2026 | DANE |
| Tasa de política monetaria | 12,25 % | Oct. 2026 | Banco de la República |
| Crecimiento acumulado del PIB | 2,1 % | Ene.–sep. 2026 | DANE; preliminar |
| UVT | $52.374 | 2026 | DIAN |
| UVT propuesta | $55.673 | 2027 | DIAN; propuesta reportada |
| Pobreza monetaria | 28,0 % | 2025 | DANE |
| Línea de pobreza mensual por persona | $482.041 | 2025 | DANE |

> [!NOTE]
> Los valores corresponden a la información suministrada y están pendientes de cotejo individual con las publicaciones originales. La UVT propuesta y el PIB preliminar no deben tratarse como cifras definitivas. El auxilio de transporte está sujeto a requisitos de elegibilidad.

## 3. Escenarios tributarios

### 3.1. Estado legislativo

Según el corte documental suministrado, al 11 de diciembre de 2026 el proyecto de Ley de Rescate Económico había superado su primer debate, sin confirmación de aprobación definitiva ni sanción presidencial. Las votaciones en plenarias estaban previstas para la semana del 14 de diciembre.

Por tanto, el simulador debe manejar ambos regímenes como escenarios independientes, no como dos leyes simultáneamente vigentes.

### 3.2. Comparación de parámetros

| Concepto | Normativa actual (base reportada) | Escenario Rescate Económico propuesto |
|---|---|---|
| Salud del asalariado | 4 % | 4–9 % |
| Salud del independiente | 12,5 % | 12,5–15,5 % |
| Tramo exento de renta | 1.090 UVT | 720 UVT |
| Nuevo tramo marginal | No aplica | 9 % |
| Renta laboral exenta del 25 %: límite anual | 790 UVT | 630 UVT |
| Límite general de deducciones y exenciones | 1.340 UVT | 1.180 UVT |
| Deducción adicional por dependiente | 72 UVT | Eliminada |
| Tarifa general de renta empresarial | 35 % | 35 % |
| Sobretasa para empresas elegibles | No generalizada | 5 puntos porcentuales |
| Exoneración patronal para empresas elegibles | Menos de 10 SMMLV | Hasta 3 SMMLV, con aportes sobre el exceso |

> [!WARNING]
> Parámetros atribuidos a la ponencia del 2 de diciembre de 2026 y a referencias públicas del primer debate. Están sujetos a modificaciones legislativas y requieren contraste con los textos oficiales, incluidas las condiciones de aplicación, vigencias y excepciones.

## 4. Arquitectura y distribución

| Componente | Características reportadas |
|---|---|
| Simulador HTML | Autónomo, ocho módulos y más de 60 parámetros configurables |
| Ejecución local | Sin instalación de dependencias, consumo de tokens de IA ni conexión a internet para las simulaciones locales |
| Compatibilidad | Funcionalidad reportada como validada en Chromium |
| Proyecto completo | Código fuente, datos históricos, simulador e integración o extensión Gemini/GCP documentada |
| Paquete de distribución | `SMMLV_Colombia_v3_Simulador_Gemini.zip` |

La integración con Gemini en GCP es independiente de la ejecución local del motor de simulación. La revisión de escenarios exportados mediante Gemini permanece como extensión documentada.

## 5. Módulos funcionales

| Módulo | Indicadores y capacidades |
|---|---|
| Resumen ejecutivo | Comparación simultánea de escenarios salariales y tributarios |
| Salarios y renta | Salario bruto y neto, salud, pensión, solidaridad, renta, compresión salarial y poder adquisitivo |
| Hogares | Ingresos familiares, alimentos, arriendo, servicios, transporte, endeudamiento, ahorro y capacidad adquisitiva |
| Otros ingresos | Independientes, informales, pensionados, empleados públicos, arrendadores, remesas, CDT y créditos |
| Empresas | Costos laborales, parafiscales, prestaciones, márgenes, precios, rentabilidad y tributación empresarial |
| Macroeconomía | Inflación, tasas de interés, consumo, PIB, productividad, empleo expuesto y transición a la informalidad |
| Estado e indexación | Pensiones mínimas, nómina pública, contratos indexados, vivienda, límites de cotización y obligaciones salariales |
| Historia y fuentes | Evolución 2016–2025, datos parciales de 2026 y referencias documentales |

## 6. Compresión salarial

El simulador permite evaluar cómo cambia la posición salarial relativa de un trabajador cuando el SMMLV aumenta a una tasa diferente de su remuneración individual.

### 6.1. Parámetros configurables

| Parámetro | Mínimo | Máximo | Paso |
|---|---:|---:|---:|
| Incremento del SMMLV | 0 % | 35 % | 0,5 pp |
| Incremento de salarios superiores | 0 % | 35 % | 0,01 pp |
| Inflación del período simulado | 0 % | 20 % | 0,1 pp |

Los valores activos de los controles no estaban disponibles en el contenido original; no se asignan valores predeterminados nuevos.

### 6.2. Fórmulas de referencia

Se definen $M_0$ y $M_1$ como el SMMLV inicial y simulado; $S_0$ y $S_1$ como el salario individual inicial y simulado; $g_m$ y $g_s$ como sus respectivos incrementos; y $\\pi$ como la inflación del período. Las tasas se expresan en forma decimal.

**Nuevo SMMLV y salario individual:**

$$M_1 = M_0(1+g_m)$$

$$S_1 = S_0(1+g_s)$$

**Equivalencia salarial en salarios mínimos:**

$$E_0 = \\frac{S_0}{M_0}, \\qquad E_1 = \\frac{S_1}{M_1}$$

**Compresión salarial relativa** (positiva cuando disminuye la equivalencia en salarios mínimos):

$$C = \\left(1-\\frac{E_1}{E_0}\\right)\\times100$$

**Variación real del salario individual:**

$$V_r = \\left(\\frac{1+g_s}{1+\\pi}-1\\right)\\times100$$

Estas fórmulas documentan una convención matemática de referencia; no se ha inspeccionado el código para confirmar que coincidan exactamente con la implementación.

### 6.3. Resultados

- Nuevo SMMLV.
- Compresión salarial relativa.
- Variación real del salario superior.
- Equivalencia salarial en SMMLV antes y después del incremento.
- Comparación entre 2026 y 2027 simulado.

La compresión salarial bruta no equivale necesariamente a una pérdida de poder adquisitivo. El HTML también incorpora aportes, impuestos y compresión del ingreso neto, según la descripción suministrada.

## 7. Microsimulación individual

### 7.1. Caso: trabajador con salario mensual de $10 millones

**Supuestos de simulación:**

| Parámetro | Valor |
|---|---:|
| Salario bruto inicial | $10.000.000 |
| Incremento del SMMLV | 10 % |
| Incremento salarial individual | 6,62 % |
| Dependientes fiscales elegibles | 2 |
| UVT 2027 utilizada | $55.673 |

### 7.2. Resultados reportados por el motor

| Indicador | Normativa actual | Rescate propuesto |
|---|---:|---:|
| Salario bruto mensual | $10.662.000 | $10.662.000 |
| Ingreso neto mensual equivalente | $9.445.566 | $8.889.859 |
| Impuesto de renta anual estimado | $3.082.246 | $5.912.410 |
| Diferencia mensual neta frente al escenario actual | $0 | −$555.707 |
| Diferencia anual frente al escenario actual | $0 | −$6.668.484 |

> **Interpretación:** la microsimulación incluye una provisión mensual del impuesto de renta anual estimado, no la retención efectiva de nómina. Los resultados tributarios se reproducen del contenido suministrado y no constituyen una liquidación tributaria certificada.

## 8. Sensibilidad macroeconómica

El modelo evita fijar como hechos relaciones causales no demostradas entre el aumento del SMMLV y los indicadores macroeconómicos. En su lugar, permite configurar parámetros para analizar distintos escenarios.

| Parámetro | Canal de impacto simulado |
|---|---|
| Elasticidad del empleo frente al costo salarial | Sensibilidad del empleo a cambios en el costo laboral |
| Traslado del aumento salarial a precios | Presiones inflacionarias |
| Respuesta del consumo y del PIB | Demanda agregada y actividad económica |
| Respuesta de la política monetaria | Posibles cambios de la tasa de referencia |
| Transmisión financiera | Tasas de crédito y rentabilidad del ahorro |
| Transición a la informalidad | Proporción del empleo perdido que podría migrar a actividades informales |

### 8.1. Escenarios comparativos

El modelo compara incrementos del SMMLV del **0 %, 5 %, 10 %, 15 %, 20 %, 25 %** y el porcentaje personalizado por el usuario.

### 8.2. Interpretación metodológica

> [!IMPORTANT]
> **[Hipótesis de simulación]** Los coeficientes iniciales son ilustrativos y no corresponden a elasticidades econométricas estimadas. Los resultados dependen de los parámetros seleccionados y no deben interpretarse como predicciones, probabilidades observadas ni evidencia causal.

## 9. Validación y limitaciones

### 9.1. Validaciones reportadas

| Prueba | Resultado reportado |
|---|---|
| Pruebas unitarias del nuevo motor | 14 de 14 aprobadas |
| Validación funcional del HTML | Chromium |
| Carga del simulador | Contenido HTML directo, debido a restricciones del entorno sobre URL de archivos locales |

Estas pruebas fueron reportadas en la documentación suministrada; no se ejecutaron nuevamente durante la edición de este README.

### 9.2. Limitaciones pendientes

- El escenario tributario propuesto no cuenta con confirmación de vigencia definitiva en el corte documental.
- La liquidación tributaria es simplificada y no contempla todos los tratamientos especiales.
- Los parámetros macroeconómicos no están calibrados causalmente.
- No se incorporaron nuevos microdatos de GEIH ni PILA.
- No se simula la totalidad de la reforma pensional ni el salario integral.
- La revisión de escenarios exportados con Gemini permanece como extensión documentada.

## 10. Evolución del observatorio

La siguiente evolución propuesta consiste en incorporar microdatos poblacionales y empresariales para cuantificar cuántas personas y organizaciones podrían ganar o perder bajo cada escenario.

### 10.1. Dimensiones de análisis

- Nivel de ingresos y posición en la distribución salarial.
- Región y ubicación geográfica.
- Sector económico y tamaño empresarial.
- Formalidad e informalidad laboral.
- Edad y composición del hogar.

### 10.2. Líneas de evolución propuestas

| Línea | Resultado esperado |
|---|---|
| Integración de microdatos | Estimaciones poblacionales ponderadas y desagregadas |
| Calibración econométrica | Parámetros respaldados por evidencia y análisis de incertidumbre |
| Distribución de ingresos | Identificación de segmentos potencialmente beneficiados o afectados |
| Movilidad económica | Evaluación de la contracción o expansión de la clase media |
| Desigualdad | Análisis distributivo bajo diferentes escenarios |
| Sostenibilidad fiscal | Evaluación de ingresos, obligaciones y gastos públicos |
| Gobernanza de datos | Trazabilidad de fuentes, versiones, supuestos y resultados reproducibles |

El objetivo es evolucionar de una microsimulación configurable a un observatorio de alcance nacional con resultados estadísticamente sustentados, sujeto a disponibilidad, representatividad y calidad de los datos. Pero dependera de presupuesto o de encontrar servicios en nube que bajo su opción free permitan cumplirlo.

## 11. Fuentes institucionales

Portales de referencia para la validación y actualización de datos y parámetros normativos. Estos enlaces no constituyen citas específicas que acrediten cada cifra presentada.

| Institución | Información de referencia |
|---|---|
| [DANE](https://www.dane.gov.co/) | IPC, PIB, GEIH, informalidad y pobreza monetaria |
| [Banco de la República](https://www.banrep.gov.co/) | Política monetaria, tasas de interés e indicadores macroeconómicos |
| [DIAN](https://www.dian.gov.co/) | UVT y normativa tributaria |
| [Ministerio de Hacienda](https://www.minhacienda.gov.co/) | Política fiscal y propuestas tributarias |
| [Ministerio del Trabajo](https://www.mintrabajo.gov.co/) | Salario mínimo y normativa laboral |
| [Cámara de Representantes](https://www.camara.gov.co/) | Proyectos de ley, ponencias y trámite legislativo |
| [Senado de la República](https://www.senado.gov.co/) | Trámite legislativo y debates |
| [UGPP](https://www.ugpp.gov.co/) | Aportes al sistema de protección social |

---

**Aviso metodológico:** el observatorio es una herramienta de análisis de escenarios económicos, laborales y tributarios. Sus resultados dependen de la calidad de los datos, las reglas aplicadas y los supuestos seleccionados. No sustituyen una liquidación tributaria oficial, un modelo econométrico validado ni una evaluación jurídica de la normativa vigente.
