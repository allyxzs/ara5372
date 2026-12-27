# 🧩 ARA 5372 · Cronista · Memoria y Aprendizaje

[![CI](https://github.com/allyxzs/ara5372/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5372/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5372/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5372/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5372/)

## Acerca de
Agente local-first y trilingüe para **Memoria y Aprendizaje** en el rol de **Cronista**. Conduce el día: guion, bienvenida y plan B.

- 🧩 Metas de memoria y aprendizaje
- 🧩 Kit de memoria y aprendizaje
- 🧩 Calendario de memoria y aprendizaje
- 🧩 Favoritos de memoria y aprendizaje

## Captura
![ARA 5372 screenshot](docs/screenshot.png)

## Demostración
![ARA 5372 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Contenido educativo de bienestar: no diagnostica y no sustituye terapia ni atención profesional. En crisis, busca ayuda profesional o de emergencia.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5372.cr` with specs in `spec/ara5372_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
