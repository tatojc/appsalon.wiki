# 🎨 Criterios Técnicos y Leyes de Usabilidad

Para garantizar una experiencia libre de fricciones, el código y las vistas implementan los siguientes principios de ingeniería de usabilidad:

* **Ley de Fitts**: Todos los botones primarios y zonas interactivas críticas (selección de bloques horarios y tarjetas de estilistas) tienen un área táctil mínima de `44x44px` en dispositivos móviles y `48x48px` en escritorio, ubicados en zonas de fácil alcance [0.1.2, cite: 1].
* **Ley de Hick**: Los menús principales y filtros de categorías del catálogo limitan las opciones visibles simultáneamente a un máximo de `7 ± 2` elementos, evitando la parálisis por análisis [0.1.2, cite: 1].
* **Ley de Tesler (Conservación de la Complejidad)**: El sistema absorbe la complejidad operativa mediante valores predeterminados inteligentes (*smart defaults*), autocompletado de preferencias por historial y formularios cortos [0.1.2, cite: 1].
* **Inclusión y Contraste (WCAG 2.1 AA)**: Paleta de colores validada para lectura bajo alta luminosidad exterior y compatibilidad semántica para lectores de pantalla [0.1.2, cite: 1].
