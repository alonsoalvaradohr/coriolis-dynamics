# Coriolis Dynamics

**Cinemática y dinámica en marcos rotatorios**

**Estado:** En desarrollo; no hay dossier final publicado. · `TATTO-07`

[Atlas de ingeniería visual](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

## 1. Alcance Preliminar

Derivación vectorial rigurosa de la cinemática en marcos de referencia rotatorios, operador derivada temporal rotacional y demostración formal de los términos de Coriolis y centrífugo.

## 2. Estándares Previstos

- **Motor documental:** LuaLaTeX modular (main.tex -> main.pdf) con patrón wrapper + body y embebido ISO 32000-1 (embedfile).
- **Síntesis gráfica:** TikZ (marcos inercial/rotatorio 3D proyectados, vectores base y trayectorias en capas PGF).
- **Validación computacional:** Verificación simbólica y trayectorias numéricas en Python (SymPy/SciPy) y MATLAB (.m).
- **Rigor paramétrico:** Formulación 100% simbólica/agnóstica en teoría y figuras canónicas; valores concretos confinados a simulations/.

## 3. Estructura del Proyecto

```text
07_demostracion_coriolis/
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

---

**Licencia:** [licencia publicada del Atlas (CERN-OHL-S-2.0)](https://github.com/alonsoalvaradohr/engineering-visual-atlas/blob/main/LICENSE). Este repositorio independiente no incorpora actualmente un archivo `LICENSE` propio; el enlace no amplía por sí mismo los permisos de reutilización.
