# Quantum Portfolio Risk

[English](README.md) · **Español**

[![license: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![python](https://img.shields.io/badge/python-3.13-blue.svg)](https://www.python.org/)
[![Qiskit](https://img.shields.io/badge/Qiskit-2.4.2-6929C4.svg)](https://github.com/Qiskit/qiskit)
[![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-ibm__fez-0F62FE.svg)](https://quantum.cloud.ibm.com)
[![qubits](https://img.shields.io/badge/qubits-12%20%7C%20110-informational.svg)](#resultados-en-hardware-real)
[![CACIC 2026](https://img.shields.io/badge/CACIC-2026-orange.svg)](https://frcu.utn.edu.ar/index.php/escuela-cacic/cursos-cacic)

**[Sitio web](https://314-ia.github.io/quantum-portfolio-risk/)** · **[Notebook en línea](https://314-ia.github.io/quantum-portfolio-risk/notebook.html)** · **[Diapositivas en PDF](FULL_PROJECT/presentacion/Aplicaciones_Financieras_Computacion_Cuantica_CACIC2026.pdf)** · **[Guía de la clase](FULL_PROJECT/README.md)**

> Material educativo y de investigación. **No es una recomendación de inversión y no demuestra ventaja cuántica:** estos circuitos se pueden simular en una laptop y un método clásico logra carteras de menor riesgo. Ver [Qué se puede afirmar y qué no](#qué-se-puede-afirmar-y-qué-no).

Circuitos cuánticos paramétricos para **estimar el riesgo de cada activo de una cartera de inversión**, armados con precios reales de mercado y ejecutados en simuladores y en una computadora cuántica de IBM. Los ángulos del circuito se calculan directamente de los datos históricos, sin el bucle de optimización que usan VQE y QAOA.

Este repositorio contiene el material de la clase **Aplicaciones Financieras en la Computación Cuántica**, dictada en la Escuela Internacional de Informática del CACIC 2026: las diapositivas y un notebook de Qiskit listo para correr.

> **Trabajo de referencia:** J. P. Braña, A. M. J. Litterio, A. Fernández et al., *A Parametric Quantum Circuit for Portfolio Risk Assessment at 110 Qubits: Three-Way Validation and a Demonstrator of the Path to Advantage via Amplitude Estimation*, aceptado en QCQSE-Chile, JCC 2026.

> **Todo el material está en español y en inglés.** La versión en inglés tiene su propio [README](README.md), su [guía](FULL_PROJECT/en/README.md), el [notebook](FULL_PROJECT/en/notebook/Quantum_Finance_CACIC2026.ipynb) con el código traducido y ejecutado, las [diapositivas](FULL_PROJECT/en/slides/Financial_Applications_of_Quantum_Computing_CACIC2026.pdf) y el [sitio web](https://314-ia.github.io/quantum-portfolio-risk/en/). Los datos y los resultados son los mismos en los dos idiomas.

## Cómo se compone el método

<p align="center">
  <img src="assets/como-se-compone-el-metodo.svg" width="100%" alt="Animación del método. Doce qubits, uno por activo. Una rotación RY carga en cada qubit el riesgo propio del activo. Compuertas CRY acoplan los activos correlacionados, lo que leemos como contagio. Al medir, la frecuencia de 1 de cada qubit es su índice de riesgo. La cartera pesa cada activo por 1 / índice: los más tranquilos pesan más.">
</p>

La animación usa los datos reales de la clase: el giro de cada flecha sale del riesgo del activo y las barras son el índice medido en `ibm_fez`. El mismo recorrido, paso a paso:

```mermaid
sequenceDiagram
    autonumber
    participant Y as Yahoo Finance<br/>(precios reales)
    participant C as Preparación clásica
    participant Q as Circuito paramétrico<br/>(un qubit por activo)
    participant B as Simulador o ibm_fez
    participant E as Cartera y evaluación

    Y->>C: 24 meses de precios de 12 acciones
    Note over C: riesgo propio R de cada activo<br/>y mapa de contagio con los pares<br/>de correlación mayor o igual a 0,6
    C->>Q: RY con ángulo 2·arcsin(√R)<br/>en el qubit de cada activo
    C->>Q: CRY entre los activos conectados
    Note over Q: sin Hadamard y sin optimizador<br/>los ángulos salen de los datos
    Q->>B: una sola ejecución con 4.000 mediciones
    B->>E: frecuencia de 1 en cada qubit<br/>= índice de riesgo del activo
    Note over E: cartera: los 12 activos<br/>pesados por 1 / índice
    Y->>E: los 12 meses siguientes a la ventana de construcción
    Note over E: volatilidad contra el mercado,<br/>Markowitz y un control clásico
```

Lo que distingue al método: **los ángulos salen de una fórmula y no de un optimizador**. Por eso alcanza con una sola ejecución del circuito, y un qubit por activo permite llegar a 110 activos en un procesador actual. El notebook también muestra por qué el circuito no arranca con compuertas Hadamard: con ellas la lectura se pliega y dos riesgos distintos dan el mismo resultado (la historia completa: [El bug silencioso de Hadamard](https://i-314.com/article-quantum-hadamard-es.html)).

## Resultados en hardware real

| Experimento | Procesador | Qubits | Diferencia promedio con el ideal |
|---|---|---|---|
| Clase, 4 de octubre de 2026 | `ibm_fez` | 12 | 0,015 |
| Trabajo de referencia, 27 de junio de 2026 | `ibm_fez` | 110 | 0,10 |

El circuito de 12 qubits se ejecutó una sola vez, con 4.000 mediciones y 3 segundos de procesador: trabajo `db1djj3id5ic73er0ceg`. La cartera armada con el resultado real reparte el dinero casi igual que la versión ideal: ningún peso difiere en más de dos puntos.

Evaluación de las carteras en FUTURO, los 12 meses posteriores a la ventana de construcción. Fue un período nunca visto en la primera evaluación; después la regla de cartera se cambió dos veces, así que estos resultados son exploratorios:

| Cartera | Rendimiento | Volatilidad anual |
|---|---|---|
| Markowitz, mínimo riesgo | +20,83 % | 9,57 % |
| Circuito cuántico, hardware real: los 12 pesados por 1 / índice | +27,35 % | 11,00 % |
| VQE: elige 6, mínima varianza | +27,28 % | 10,96 % |
| SPY, el mercado | +31,08 % | 12,49 % |

El objetivo del método es bajar el riesgo, así que la columna que importa es la volatilidad.

Cinco meses posteriores, del 30 de abril al 30 de septiembre de 2026, con las carteras congeladas: análogo clásico 10,0 %, circuito 10,5 %, VQE 12,4 %, SPY 12,4 %, Markowitz 13,6 %. El orden entre métodos cambia respecto de FUTURO: ninguna ventaja es robusta. La tabla completa está en la sección 8 del notebook. La tabla completa y el detalle por activo están en la [guía de la clase](FULL_PROJECT/README.md).

## Qué se puede afirmar y qué no

- **El circuito corre en hardware actual.** Con 12 qubits el resultado real casi coincide con el ideal. Con 110 qubits el ruido crece y el orden general de riesgo se mantiene.
- **No hay ventaja cuántica.** Estos circuitos se pueden simular en una laptop, y un método clásico como el de Markowitz logra carteras de menor riesgo. La prueba de control es más dura: con la misma regla de cartera, pesar los 12 activos por 1 / volatilidad histórica rinde mejor que pesarlos por el índice del circuito, en FUTURO y en los cinco meses posteriores. En esta muestra, el orden del circuito no mejora al orden clásico más simple.
- **Transparencia.** La regla de cartera se cambió dos veces después de ver la primera evaluación: de "6 de menor índice, pesos 1 / índice" a "6 con mínima varianza", y de ahí a la actual, "los 12 por 1 / índice", elegida por diseño para que ningún número fuera una decisión nuestra. Las tres se evaluaron en el mismo período, así que las cifras son exploratorias.
- **El valor está en el método de validación.** El circuito se compara contra su versión ideal y contra un modelo clásico, y una posible línea hacia una ventaja algorítmica es usarlo dentro de la estimación de amplitud cuántica, que en teoría reduce las muestras necesarias.

## Cómo correrlo

```bash
git clone https://github.com/314-ia/quantum-portfolio-risk.git
cd quantum-portfolio-risk/FULL_PROJECT
python3 -m venv .venv
.venv/bin/pip install -r notebook/requirements.txt
.venv/bin/jupyter lab notebook/Finanzas_Cuanticas_CACIC2026.ipynb
```

- Las versiones fijadas exigen Python 3.12 como mínimo. Se probó con Python 3.13.
- El notebook corre de arriba hacia abajo en alrededor de un minuto. Todo lo cuántico se ejecuta en simuladores, salvo un paso opcional que envía el circuito a una computadora real de IBM.
- Los precios se bajan de Yahoo Finance al ejecutar.
- Cómo correr en hardware real, y más detalle, en la [guía de la clase](FULL_PROJECT/README.md).

## Contenido

- [`FULL_PROJECT/notebook/Finanzas_Cuanticas_CACIC2026.ipynb`](FULL_PROJECT/notebook/Finanzas_Cuanticas_CACIC2026.ipynb): el notebook de la clase, ya ejecutado, con salidas y figuras
- [`FULL_PROJECT/presentacion/`](FULL_PROJECT/presentacion/): las 30 diapositivas en PDF, con un anexo que explica el notebook sección por sección
- [`FULL_PROJECT/notebook/datos/`](FULL_PROJECT/notebook/datos/): resultado real del circuito de 12 qubits y datos del experimento de 110 qubits
- [`FULL_PROJECT/material_extra/figuras/`](FULL_PROJECT/material_extra/figuras/): las figuras de las diapositivas
- [`FULL_PROJECT/README.md`](FULL_PROJECT/README.md): la guía de la clase
- [`FULL_PROJECT/en/`](FULL_PROJECT/en/): la versión completa en inglés, con su guía, el notebook, las diapositivas y las figuras
- [`docs/`](docs/): el [sitio web](https://314-ia.github.io/quantum-portfolio-risk/) del proyecto, en español y en inglés, con el notebook ejecutado para leer en línea
- [`assets/`](assets/): la animación del método, en los dos idiomas, y los guiones que generan la animación y las páginas del notebook

Está previsto sumar más adelante el código del trabajo de investigación en el que se basa la clase.

## Contexto

La teoría moderna de carteras de Markowitz busca la combinación de activos con menor riesgo para un rendimiento dado. Los optimizadores cuánticos más conocidos, VQE y QAOA, atacan ese problema con un circuito cuyos ángulos ajusta un optimizador clásico, en un bucle de muchas ejecuciones.

Este trabajo toma otro camino: no optimiza, mide. Carga en cada qubit el riesgo propio de un activo, acopla los activos correlacionados con compuertas controladas, lo que interpretamos como contagio, y lee un índice de riesgo por activo. La clase recorre los dos caminos con los mismos datos y los compara con el método clásico.

La clase forma parte del Curso 3, "Fundamentos e Intuición del Cómputo Cuántico – De los Principios a sus Aplicaciones", de la XXX Escuela Internacional de Informática del CACIC 2026, en la UTN Facultad Regional Concepción del Uruguay, del 5 al 9 de octubre de 2026.

## Cómo citar

Para citar el **material del curso**, este repositorio:

```bibtex
@misc{brana2026finanzascuanticas,
  author       = {Brana, Juan Pablo and Fernandez, Alejandro and Litterio, Alejandra M. J.},
  title        = {Aplicaciones Financieras en la Computaci{\'o}n Cu{\'a}ntica},
  year         = {2026},
  howpublished = {Material del curso, XXX Escuela Internacional de Inform{\'a}tica, CACIC 2026},
  url          = {https://github.com/314-ia/quantum-portfolio-risk}
}
```

Para citar el **método**, el trabajo de referencia:

```bibtex
@inproceedings{brana2026parametric,
  author    = {Brana, Juan Pablo and Litterio, Alejandra M. J. and Fernandez, Alejandro and others},
  title     = {A Parametric Quantum Circuit for Portfolio Risk Assessment at 110 Qubits: Three-Way Validation and a Demonstrator of the Path to Advantage via Amplitude Estimation},
  booktitle = {Workshop Chileno de Computaci{\'o}n Cu{\'a}ntica e Ingenier{\'i}a de Software Cu{\'a}ntico (QCQSE-Chile), JCC 2026},
  year      = {2026},
  note      = {Aceptado}
}
```

## Licencia

MIT: ver [LICENSE](LICENSE). Los precios de mercado provienen de Yahoo Finance y no se redistribuyen en este repositorio: el notebook los descarga al ejecutarse.

## Autores

- Juan Pablo Braña, CAETI, Universidad Abierta Interamericana
- Alejandro Fernández, LIFIA, Universidad Nacional de La Plata
- Alejandra M. J. Litterio, CAETI, Universidad Abierta Interamericana

El repositorio se publica en la organización de GitHub de [I-314](https://i-314.com/index-es.html), donde J. P. Braña dirige la investigación en computación cuántica; más trabajos abiertos en [i-314.com/open-source](https://i-314.com/open-source-es.html).
