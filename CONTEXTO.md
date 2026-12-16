# Sistema de Monitoreo y Detección de Anomalías en Alcantarillado

## Contexto

En redes de conducción y evacuación de aguas residuales —y en su representación a escala mediante modelos físicos y computacionales—, las variaciones anómalas en el caudal o en el nivel del agua suelen evidenciarse de forma tardía cuando no existe un monitoreo continuo ni criterios automatizados de diagnóstico. Con el fin de validar la lógica de adquisición, análisis y actuación antes de escalar el concepto, se desarrolla un prototipo a escala integrado por un sistema embebido programado en C++, etapas de sensado y actuación, y un entorno de modelado y visualización para analizar el comportamiento hidráulico del sistema[cite: 1, 2, 3, 4, 5, 6, 7, 8].

### 1. Problemática
* **Detección tardía de anomalías hidráulicas:** La presencia de fugas, obstrucciones parciales o totales y sobrecargas en los tramos de conducción puede pasar inadvertida hasta provocar desbordamientos, pérdidas de flujo o afectaciones operativas en el sistema.
* **Incompatibilidades eléctricas y restricciones del hardware:** La integración de sensores de caudal (como el YF-S401), módulos de relé optoacoplados, actuadores de corriente alterna (bomba sumergible PF-228 de 110 V AC) y microcontroladores (como el ESP32 y Arduino) exige resolver diferencias de niveles lógicos (5 V frente a 3.3 V), garantizar aislamiento galvánico y considerar las limitaciones físicas y de rendimiento hidráulico reales del prototipo.
* **Limitaciones en la trazabilidad y el registro de eventos:** La ausencia de un almacenamiento sistemático de las mediciones, las variaciones calculadas entre puntos de control y las alertas emitidas dificulta la verificación del desempeño del sistema y el diagnóstico posterior de los eventos[cite: 1, 4, 6, 7, 8].

### 2. Objetivos
* **Objetivo general:** Diseñar, implementar y validar un sistema de monitoreo y detección de anomalías en una tubería de alcantarillado a escala que procese mediciones de caudal y nivel, clasifique el estado operativo del sistema mediante reglas lógicas y genere alertas y registros trazables.
* **Objetivos específicos:**
  * Diseñar un algoritmo en C++ capaz de leer y procesar mediciones de caudal y nivel del agua correspondientes a los puntos de control establecidos en la tubería (P1, P2 y P3).
  * Implementar la lectura y el almacenamiento persistente de datos mediante archivos (`ifstream` y `ofstream`), empleando inicialmente mediciones simuladas para verificar la lógica del programa.
  * Establecer umbrales y condiciones lógicas (`if` / `else`) que permitan contrastar las mediciones e identificar comportamientos anormales asociados a posibles fugas, obstrucciones y sobrecargas.
  * Integrar el software de control con el hardware del prototipo (microcontroladores, sensores, etapa de potencia con aislamiento optoacoplado y reloj en tiempo real) para evaluar su funcionamiento con variables físicas.
  * Generar alertas automáticas y registros con marca temporal que informen el estado de la tubería y respalden el análisis técnico de los resultados[cite: 1, 3, 4, 6, 7, 8].

### 3. Alcance
* **Componentes incluidos:** El desarrollo abarca el diseño lógico en C++, las pruebas iniciales mediante archivos de entrada y salida, la implementación del prototipo a escala con sus etapas hidráulica, electrónica y de control (sensores de caudal, medición de nivel, bomba sumergible con relé optoacoplado y registro de eventos), así como la documentación y representación visual del sistema.
* **Componentes excluidos:** Quedan fuera del alcance la construcción de infraestructura sanitaria a escala urbana, la conexión o prueba directa sobre redes públicas de alcantarillado en operación y los procesos formales de certificación normativa o industrial más allá de las pruebas de laboratorio y validación del prototipo[cite: 1, 2, 3, 4, 6, 7, 8].

### 4. Ruta, *Roadmap* o Cronograma
1. **Diseño y selección de componentes:** Definición de la arquitectura del sistema, selección de sensores, actuadores y microcontroladores, análisis de compatibilidad eléctrica (niveles de tensión y aislamiento galvánico) y planificación de las estructuras físicas.
2. **Construcción del prototipo e integración de hardware:** Fabricación de las estructuras a escala (como pozo de inspección, depósitos y tramos de conducción), montaje de sensores, configuración de módulos de control y reloj, y cableado de las etapas de señal y potencia.
3. **Desarrollo del software y lógica de control:** Programación del algoritmo de lectura y comparación de datos, definición de umbrales para la clasificación de anomalías, gestión de señales de control y generación automatizada de informes y registros.
4. **Pruebas, validación y documentación final:** Ejecución de ensayos bajo condiciones normales y escenarios de anomalía (fuga, obstrucción y sobrecarga), ajuste de parámetros y redacción del informe final junto con las conclusiones y recomendaciones[cite: 1, 2, 3, 4, 5, 6, 7, 8].

