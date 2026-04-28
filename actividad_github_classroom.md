# Práctica Temática: **Asistente de Estudio en Terminal**

## 1) Descripción general
En esta actividad diseñarás una **propuesta de proyecto pequeño** para una práctica temática orientada a terminal y documentación técnica.

Tu objetivo principal es **planear, documentar y justificar** tu idea antes de escribir mucho código.

### Lenguaje principal (elige uno)
- ARM64 Assembly
- C
- Python
- Bash

> **Recomendación importante:** si eliges **ARM64 Assembly**, limita tu alcance a un programa **muy pequeño** (por ejemplo, utilidades sencillas de entrada/salida o manipulación básica de cadenas/números).

### Enfoque de la actividad
- Priorizar documentación y diseño del proyecto.
- Mantener un alcance realista para completarse con herramientas gratuitas (Codex u otra IA con límites).
- Evitar proyectos grandes o con dependencias complejas.

---

## 2) Restricciones del proyecto
Para mantener la práctica compacta y evaluable:

- ❌ No usar frameworks pesados.
- ❌ No usar APIs pagadas o servicios en la nube.
- ❌ No usar bases de datos.
- ❌ No usar contenedores (Docker, etc.).
- ✅ Sí usar herramientas estándar del sistema y librerías básicas del lenguaje elegido.
- ✅ Proyecto enfocado en consola/terminal y archivos locales.

---

## 3) Entregables del estudiante
Tu repositorio debe incluir como mínimo:

- `README.md`
- `docs/propuesta.md`
- `docs/caso_de_uso.md`
- `docs/estructura_repositorio.md`
- `docs/plan_de_pruebas.md`

Opcionales (si aplica):
- `src/`
- `scripts/`
- `tests/`

---

## 4) Estructura recomendada del repositorio
```text
nombre-del-proyecto/
├── README.md
├── docs/
│   ├── propuesta.md
│   ├── caso_de_uso.md
│   ├── estructura_repositorio.md
│   └── plan_de_pruebas.md
├── src/
│   └── main.<ext>
├── scripts/
│   └── run.sh
└── tests/
    └── test_plan.md
```

---

## 5) Contenido mínimo por archivo

### `README.md`
Incluye:
1. Nombre del proyecto.
2. Lenguaje principal elegido y justificación breve.
3. Objetivo general.
4. Alcance (qué sí hace y qué no hace).
5. Instrucciones básicas de ejecución (aunque sean preliminares).

### `docs/propuesta.md`
Incluye:
1. Título de la propuesta.
2. Problema que quieres resolver.
3. Usuario objetivo.
4. Alcance funcional (mínimo 3 funciones y máximo 6).
5. Lista de entradas/salidas esperadas.
6. Criterios de éxito de la práctica.

### `docs/caso_de_uso.md`
Incluye:
1. Contexto del caso de uso.
2. Escenario principal paso a paso.
3. Escenarios alternos o de error.
4. Resultado esperado para el usuario.

### `docs/estructura_repositorio.md`
Incluye:
1. Árbol del repositorio (actualizado).
2. Propósito de cada carpeta/archivo.
3. Convenciones de nombres (archivos, funciones, scripts).

### `docs/plan_de_pruebas.md`
Incluye:
1. Casos de prueba funcionales (mínimo 5).
2. Entradas de prueba.
3. Salidas esperadas.
4. Criterios de validación.
5. Riesgos y limitaciones conocidas.

---

## 6) Sugerencias de temas pequeños (elige uno o propón uno equivalente)
- Mini toolkit de operaciones básicas en terminal.
- Organizador simple de archivos por extensión/fecha.
- Reporteador de información del sistema (CPU, memoria, procesos básicos).
- Juego corto de repaso de comandos.
- Asistente de estudio con tarjetas de preguntas desde archivos de texto.

---

## 7) Rúbrica sugerida (100 puntos)
- **Claridad de la propuesta**: 25 pts
- **Calidad de documentación** (`docs/`): 35 pts
- **Coherencia de estructura del repositorio**: 15 pts
- **Plan de pruebas completo y verificable**: 15 pts
- **Viabilidad técnica del alcance**: 10 pts

---

## 8) Criterios de aceptación
Se considera **completa** la actividad cuando:
- Están presentes todos los archivos obligatorios.
- La propuesta tiene alcance pequeño y realista.
- El caso de uso está claramente explicado.
- El plan de pruebas tiene casos concretos con entradas y salidas esperadas.
- La estructura del repositorio coincide con lo documentado.

---

## 9) Instrucciones de entrega (GitHub Classroom)
1. Acepta la asignación de GitHub Classroom.
2. Crea commits claros por avance (documentación, estructura, pruebas, etc.).
3. Sube el repositorio con todos los entregables.
4. Verifica que el docente pueda abrir y leer los archivos Markdown sin dependencias externas.

---

## 10) Plantilla rápida de inicio para `docs/propuesta.md`
```md
# Propuesta: <nombre del proyecto>

## Problema
<qué problema resuelve y por qué importa>

## Usuario objetivo
<quién lo usaría>

## Lenguaje principal elegido
<ARM64 Assembly | C | Python | Bash>

## Alcance funcional
1. <función 1>
2. <función 2>
3. <función 3>

## Entradas y salidas
- Entrada 1: ...
- Salida esperada 1: ...

## Criterios de éxito
- <criterio 1 medible>
- <criterio 2 medible>
```

> Consejo final: empieza por una idea pequeña, bien documentada y comprobable. Es mejor un proyecto corto y sólido que uno grande e incompleto.
