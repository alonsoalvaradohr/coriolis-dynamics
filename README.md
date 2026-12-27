<div align="center">

# Coriolis Dynamics
### Cinemática y dinámica en marcos rotatorios

[![Objetivo](https://img.shields.io/badge/Documentacion-objetivo-005596?style=for-the-badge)](GOAL.md)
[![Plan](https://img.shields.io/badge/Ruta-desarrollo-479A5F?style=for-the-badge)](PLAN.md)
[![Estado](https://img.shields.io/badge/Estado-En_desarrollo-64748B?style=for-the-badge)](PLAN.md)

[Atlas de ingeniería](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

</div>

---

## Estado de partida

Este proyecto conserva su estructura inicial y sus documentos de objetivo y planificación. No existe todavía un dossier final ni un esquema validado publicado; la portada no simula una lámina terminada.

---

## Ruta de desarrollo prevista

Secuencia propuesta para preparar los entregables técnicos; no representa un desarrollo terminado.

~~~mermaid
flowchart LR
    A["Definir marco inercial y rotatorio"] --> B
    B["Derivar operador temporal"] --> C
    C["Obtener términos de aceleración"] --> D
    D["Validar modelo y lámina"]
    classDef a fill:#1e293b,stroke:#3b82f6,color:#f8fafc
    classDef b fill:#0f172a,stroke:#10b981,color:#f8fafc
    class A,B a
    class C,D b
~~~

---

## 1. Alcance Preliminar

Derivación vectorial rigurosa de la cinemática en marcos de referencia rotatorios, operador derivada temporal rotacional y demostración formal de los términos de Coriolis y centrífugo.

## 2. Estándares Previstos

- **Motor documental:** LuaLaTeX modular (main.tex -> main.pdf) con patrón wrapper + body y embebido ISO 32000-1 (embedfile).
- **Síntesis gráfica:** TikZ (marcos inercial/rotatorio 3D proyectados, vectores base y trayectorias en capas PGF).
- **Validación computacional:** Verificación simbólica y trayectorias numéricas en Python (SymPy/SciPy) y MATLAB (.m).
- **Rigor paramétrico:** Formulación 100% simbólica/agnóstica en teoría y figuras canónicas; valores concretos confinados a simulations/.

## 3. Estructura del Proyecto

```text
coriolis-dynamics/
├── README.md          # Esta ficha del proyecto
├── GOAL.md            # Meta, criterios verificables y restricciones (pendiente de detalle)
├── PLAN.md            # Plan táctico de capítulos y Phase Gates (pendiente de detalle)
├── KnowledgeBase/     # Fuentes primarias y catálogo de referencias
├── preamble/          # Preámbulos modulares LaTeX
├── chapters/          # Capítulos del dossier
├── appendices/        # Anexos y modelos embebidos ISO 32000-1
├── figures/tikz/      # Figuras vectoriales standalone
├── simulations/       # Modelos verificables (python, matlab)
└── attachments/       # Entregables consolidados
```

## Próximo entregable

Especificar y validar la derivación vectorial y una lámina reproducible de los marcos de referencia. No se declara una prueba o simulación completa hasta que exista evidencia.


## Criterios mínimos de entrega

- [ ] Convenciones vectoriales, unidades y fuentes primarias.
- [ ] Derivación vectorial de términos en marcos rotatorios.
- [ ] Dossier LuaLaTeX y diagrama vectorial reproducibles.
- [ ] Trayectorias de validación y resultados documentados.

Los criterios son pendientes de trabajo, no certifican avances técnicos.

---

## Contribuciones y comunidad

[Guía de contribución](CONTRIBUTING.md) · [Código de conducta](CODE_OF_CONDUCT.md) · [Citación del repositorio](CITATION.cff)

Las sugerencias y revisiones documentadas son bienvenidas mediante issues y pull requests. No se considera aceptado un cambio hasta satisfacer los criterios del proyecto.


**Referencias técnicas:** [objetivo](GOAL.md) y [plan](PLAN.md). Los estándares y métodos previstos deben verificarse antes de declarar cumplimiento.


## Licencia y citación

[Licencia CERN-OHL-S-2.0 del proyecto de referencia original](https://github.com/alonsoalvaradohr/linear-regulated-power-supply/blob/v1.0.0/LICENSE). Este repositorio independiente no incorpora actualmente un archivo LICENSE propio; el enlace no amplía por sí mismo los permisos de reutilización.

<div align="center">
<sub>Alonso Alvarado Hernández · Ingeniería, documentación y reproducibilidad.</sub>
</div>
