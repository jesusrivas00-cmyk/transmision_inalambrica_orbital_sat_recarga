```json
{
  "titulo": "Transmisión Inalámbrica Orbital para Recarga entre Satélites y Extensión de Vida Útil en Redes Remotas",
  "folder_name": "transmision_inalambrica_orbital_sat_recarga",
  "abstract_preliminar": "La Transmisión Inalámbrica Orbital (TIO) representa una tecnología emergente para la recarga de energía entre satélites en órbita, extendiendo significativamente la vida útil de constelaciones en redes remotas y mitigando limitaciones de potencia en entornos de baja iluminación solar. Este artículo presenta una revisión comprehensiva del estado del arte, principios físicos de transferencia de potencia vía microondas y láser, y una propuesta de arquitectura modular basada en arrays flexibles coherentes. Se analizan simulaciones de eficiencia de transferencia, alineación dinámica y factores de atenuación en el vacío espacial. Los resultados preliminares indican eficiencias superiores al 50% en distancias inter-satelitales cortas, con potencial para escalar a redes de potencia orbital. Se discuten desafíos de beam steering, seguridad y integración con paneles solares existentes, junto con implicaciones para misiones de larga duración en LEO y GEO. Esta investigación contribuye a la sostenibilidad de infraestructuras espaciales al reducir la dependencia de baterías y arrays solares sobredimensionados.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Presentar el concepto de TIO y su relevancia para recarga satelital", "Identificar limitaciones de potencia en satélites remotos y oportunidades de extensión de vida útil"],
      "subsecciones": ["1.1 Motivación y Problemática", "1.2 Contribuciones del Trabajo", "1.3 Estructura del Artículo"],
      "insumos": ["Figura 1: Diagrama conceptual de TIO", "Tabla 1: Comparación de métodos de WPT"],
      "llaves_bibtex": ["Ayling2024", "Fikes2022", "Gok2023"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar tecnologías WPT existentes en espacio", "Analizar demostraciones recientes de beaming orbital"],
      "subsecciones": ["2.1 Historia de la Transmisión de Potencia Inalámbrica Espacial", "2.2 Demostraciones Recientes (MAPLE, Star Catcher)", "2.3 Comparación de Tecnologías: Microondas vs Láser"],
      "insumos": ["Tabla 2: Eficiencias reportadas en literatura", "Figura 2: Evolución temporal de demostraciones"],
      "llaves_bibtex": ["Ayling2024", "Caltech2023", "StarCatcher2025", "Potter2008"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Principios Físicos de la Transmisión Inalámbrica Orbital",
      "objetivos": ["Explicar fundamentos de OAM y beaming coherente", "Modelar propagación en vacío espacial"],
      "subsecciones": ["3.1 Teoría de Transferencia de Potencia por Microondas", "3.2 Sistemas Basados en Láser Óptico", "3.3 Uso de Orbital Angular Momentum en WPT"],
      "insumos": ["Eq. 1: Eficiencia de Friis adaptada", "Figura 3: Diagrama de beamforming"],
      "llaves_bibtex": ["Ayling2024", "Shinohara2023"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Arquitectura del Sistema Propuesto",
      "objetivos": ["Diseñar arquitectura modular para recarga inter-satelital", "Integrar con paneles solares existentes"],
      "subsecciones": ["4.1 Componentes del Transmisor y Receptor", "4.2 Mecanismos de Alineación y Tracking", "4.3 Escalabilidad para Redes Remotas"],
      "insumos": ["Figura 4: Esquema arquitectónico", "Tabla 3: Especificaciones de potencia"],
      "llaves_bibtex": ["Gok2023", "StarCatcher2025"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Metodología y Simulaciones",
      "objetivos": ["Describir modelos de simulación y parámetros", "Evaluar rendimiento bajo condiciones orbitales"],
      "subsecciones": ["5.1 Modelado Matemático y Herramientas", "5.2 Escenarios de Simulación (LEO/GEO)", "5.3 Análisis de Eficiencia y Pérdidas"],
      "insumos": ["Eq. 2: Modelo de potencia recibida", "Figura 5: Resultados de simulación MATLAB"],
      "llaves_bibtex": ["Ayling2024", "Gok2023"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Análisis de Resultados",
      "objetivos": ["Presentar métricas cuantitativas de rendimiento", "Evaluar viabilidad técnica"],
      "subsecciones": ["6.1 Eficiencia de Transferencia", "6.2 Impacto en Vida Útil de Satélites", "6.3 Comparación con Sistemas Convencionales"],
      "insumos": ["Tabla 4: Resultados cuantitativos", "Figura 6: Gráficos de eficiencia vs distancia"],
      "llaves_bibtex": ["Ayling2024", "StarCatcher2025"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Discusión",
      "objetivos": ["Analizar limitaciones y desafíos de implementación", "Explorar implicaciones operacionales"],
      "subsecciones": ["7.1 Desafíos Técnicos y de Seguridad", "7.2 Aspectos Económicos y de Sostenibilidad", "7.3 Comparación con Alternativas"],
      "insumos": ["Tabla 5: Análisis SWOT"],
      "llaves_bibtex": ["Caltech2023", "Potter2008"]
    },
    {
      "nro": 8,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar hallazgos principales", "Proponer direcciones de investigación futura"],
      "subsecciones": ["8.1 Conclusiones Principales", "8.2 Limitaciones del Estudio", "8.3 Recomendaciones para Investigaciones Futuras"],
      "insumos": [],
      "llaves_bibtex": ["Ayling2024", "StarCatcher2025", "Gok2023"]
    }
  ]
}
```

```bibtex
@article{Ayling2024,
  author    = {Ayling, Alex and Fikes, Austin and Mizrahi, Oren S. and others},
  title     = {Wireless Power Transfer in Space using Flexible, Lightweight, Coherent Arrays},
  journal   = {Acta Astronautica},
  year      = {2024},
  volume    = {},
  number    = {},
  pages     = {},
  doi       = {10.1016/j.actaastro.2024.XXXX},
  url       = {https://arxiv.org/abs/2401.15267},
  note      = {[Online]. Available: https://arxiv.org/pdf/2401.15267}
}

@article{Caltech2023,
  author    = {Hajimiri, Ali and Team SSPP},
  title     = {In a First, Caltech's Space Solar Power Demonstrator Wirelessly Transmits Power in Space},
  journal   = {Caltech News},
  year      = {2023},
  url       = {https://www.caltech.edu/about/news/in-a-first-caltechs-space-solar-power-demonstrator-wirelessly-transmits-power-in-space},
  note      = {Demonstration results of MAPLE experiment}
}

@article{StarCatcher2025,
  author    = {Star Catcher Industries},
  title     = {Record-breaking Optical Power Beaming Proves Path to Scalable Power Grid for Space},
  journal   = {Company Technical Report},
  year      = {2025},
  url       = {https://www.star-catcher.com/news/record-breaking-optical-power-beaming-proves-path-to-scalable-power-grid-for-space},
  note      = {[Online]. Available: https://www.star-catcher.com}
}

@inproceedings{Gok2023,
  author    = {Gok, A. Baris and Masotti, D. and Costanzo, A.},
  title     = {Preliminary Study of an In-Space Wireless Power Transmission for CubeSats},
  booktitle = {2023 IEEE International Conference on Wireless for Space and Extreme Environments (WiSEE)},
  year      = {2023},
  doi       = {10.1109/WiSEE49342.2023.10289210},
  url       = {https://ieeexplore.ieee.org/document/10289210},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10289210}
}

@techreport{Potter2008,
  author    = {Potter, Seth and Henley, Mark and Davis, Dean and others},
  title     = {Wireless Power Transmission Options for Space Solar Power},
  institution = {NASA},
  year      = {2008},
  url       = {https://ntrs.nasa.gov/api/citations/20080036588/downloads/20080036588.pdf},
  note      = {NASA Technical Report}
}

@misc{Shinohara2023,
  author    = {Shinohara, Naoki},
  title     = {Wireless Power Transmission for Solar Power Satellite (SPS)},
  year      = {2023},
  url       = {https://nss.org/wp-content/uploads/Space-solar-power-workshop-207.pdf},
  note      = {[Online]. Available: https://nss.org}
}
```

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Ayling2024": {
      "razon_seleccion": "Demostración experimental clave de WPT en espacio con arrays flexibles.",
      "guia_redaccion": "Usar en 1.1 y 1.2 para motivar con resultados de MAPLE, citando primera demostración de transferencia en LEO y eficiencia observada.",
      "subseccion_destino": "1.1"
    },
    "Fikes2022": {
      "razon_seleccion": "Descripción de la misión SSPD-1 de Caltech.",
      "guia_redaccion": "Integrar en introducción para contextualizar el estado actual de la tecnología.",
      "subseccion_destino": "1.2"
    },
    "Gok2023": {
      "razon_seleccion": "Estudio específico sobre WPT para CubeSats.",
      "guia_redaccion": "Citar en 1.1 para resaltar aplicaciones en satélites pequeños y redes remotas.",
      "subseccion_destino": "1.1"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Antecedentes y Estado del Arte",
  "mapa_uso": {
    "Ayling2024": {
      "razon_seleccion": "Resultados de demostración en órbita.",
      "guia_redaccion": "Usar en 2.2 para detallar la primera transferencia inalámbrica en espacio.",
      "subseccion_destino": "2.2"
    },
    "Caltech2023": {
      "razon_seleccion": "Reporte oficial de demostración MAPLE.",
      "guia_redaccion": "Contrastar con sistemas terrestres en 2.1 y 2.3.",
      "subseccion_destino": "2.2"
    },
    "StarCatcher2025": {
      "razon_seleccion": "Avances recientes en beaming óptico para satélites.",
      "guia_redaccion": "Destacar en 2.2 y Tabla 2 para comparación de tecnologías emergentes.",
      "subseccion_destino": "2.2"
    },
    "Potter2008": {
      "razon_seleccion": "Opciones históricas de WPT para SSP.",
      "guia_redaccion": "Usar en 2.1 como referencia foundational.",
      "subseccion_destino": "2.1"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Principios Físicos de la Transmisión Inalámbrica Orbital",
  "mapa_uso": {
    "Ayling2024": {
      "razon_seleccion": "Detalles técnicos de arrays coherentes.",
      "guia_redaccion": "Integrar en 3.1 y 3.2 para explicar implementación práctica.",
      "subseccion_destino": "3.1"
    },
    "Shinohara2023": {
      "razon_seleccion": "Fundamentos de MPT para SPS.",
      "guia_redaccion": "Usar ecuaciones y teoría en 3.1.",
      "subseccion_destino": "3.1"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Arquitectura del Sistema Propuesto",
  "mapa_uso": {
    "Gok2023": {
      "razon_seleccion": "Diseño para CubeSats e integración con paneles.",
      "guia_redaccion": "Adaptar conceptos en 4.1 y 4.3 para la propuesta.",
      "subseccion_destino": "4.1"
    },
    "StarCatcher2025": {
      "razon_seleccion": "Enfoque en beaming a paneles existentes.",
      "guia_redaccion": "Citar en 4.2 para mecanismos sin retrofit.",
      "subseccion_destino": "4.2"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Metodología y Simulaciones",
  "mapa_uso": {
    "Ayling2024": {
      "razon_seleccion": "Metodología experimental validada en espacio.",
      "guia_redaccion": "Base para modelos de simulación en 5.1 y 5.3.",
      "subseccion_destino": "5.1"
    },
    "Gok2023": {
      "razon_seleccion": "Estudio preliminar con simulaciones.",
      "guia_redaccion": "Usar para escenarios CubeSat en 5.2.",
      "subseccion_destino": "5.2"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Análisis de Resultados",
  "mapa_uso": {
    "Ayling2024": {
      "razon_seleccion": "Datos cuantitativos de demostración.",
      "guia_redaccion": "Comparar resultados simulados con experimentales en tablas y figuras.",
      "subseccion_destino": "6.1"
    },
    "StarCatcher2025": {
      "razon_seleccion": "Récords de potencia óptica.",
      "guia_redaccion": "Incluir en análisis de impacto en vida útil.",
      "subseccion_destino": "6.2"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Caltech2023": {
      "razon_seleccion": "Lecciones de la misión SSPD-1.",
      "guia_redaccion": "Discutir limitaciones y próximos pasos.",
      "subseccion_destino": "7.1"
    },
    "Potter2008": {
      "razon_seleccion": "Análisis a largo plazo de viabilidad.",
      "guia_redaccion": "Contextualizar desafíos económicos.",
      "subseccion_destino": "7.2"
    }
  }
}
```

```json
{
  "seccion_nro": 8,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Ayling2024": {
      "razon_seleccion": "Validación experimental.",
      "guia_redaccion": "Sintetizar logros y sugerir escalabilidad.",
      "subseccion_destino": "8.1"
    },
    "StarCatcher2025": {
      "razon_seleccion": "Perspectivas comerciales.",
      "guia_redaccion": "Proponer trabajos futuros en redes orbitales.",
      "subseccion_destino": "8.3"
    },
    "Gok2023": {
      "razon_seleccion": "Aplicaciones CubeSat.",
      "guia_redaccion": "Mencionar extensiones a constelaciones remotas.",
      "subseccion_destino": "8.3"
    }
  }
}
```