# TyZero Security

Herramientas prácticas de ciberseguridad de código abierto, desarrolladas con foco en resultados claros, publicaciones verificables y uso responsable.

Creado y mantenido por [TyZero](https://github.com/TyronZero).

[Read in English](https://github.com/tyzero-security/.github/blob/main/profile/README.md)

## Proyectos

| Herramienta | Lenguaje | Propósito | Estado |
|---|---|---|---|
| [tyrecon](https://github.com/tyzero-security/tyrecon) | Go | Reconocimiento de subdominios, inventario de activos e informes PDF/HTML para dominios autorizados | Activo (v0.x) |

Nuevas herramientas de código abierto (en Go y Rust, entre otros lenguajes) se publicarán aquí a medida que alcancen un estado estable y documentado.

## Principios de ingeniería

- **Resultados claros:** Priorizar hallazgos útiles, datos estructurados e informes legibles en lugar de ruido sin contexto.
- **Solo uso autorizado:** Las herramientas están pensadas para evaluación defensiva, inventario e investigación en sistemas propios o con permiso explícito por escrito. La explotación automática y la evasión quedan fuera de alcance.
- **Distribución verificable:** Los paquetes oficiales se compilan en GitHub Actions y se publican con [GitHub Artifact Attestations](https://docs.github.com/en/actions/security-for-github-actions/using-artifact-attestations) para verificar su origen antes de ejecutarlos.
- **Alcance y pruebas transparentes:** Cada repositorio documenta qué plataformas se han probado, cuáles no y sus limitaciones conocidas.
- **Documentación bilingüe:** Documentación principal en inglés acompañada de su versión en español (`README.es.md`).

## Verificación de publicaciones oficiales

Antes de descomprimir o ejecutar un paquete descargado de un repositorio de TyZero Security, verifica su origen con [GitHub CLI](https://cli.github.com/) (`gh`):

```sh
gh attestation verify ARCHIVO \
  --repo tyzero-security/REPO \
  --signer-workflow tyzero-security/REPO/.github/workflows/release.yml \
  --source-ref refs/tags/vVERSION
```

Consulta el `README.md` o `README.es.md` de cada repositorio para ver los nombres exactos de paquetes e instrucciones de verificación.

## Políticas y comunidad

- [Uso responsable y exención de responsabilidad](https://github.com/tyzero-security/.github/blob/main/DISCLAIMER.md)
- [Política de seguridad](https://github.com/tyzero-security/.github/blob/main/SECURITY.md)
- [Guía de contribución](https://github.com/tyzero-security/.github/blob/main/CONTRIBUTING.md)
- [Código de conducta](https://github.com/tyzero-security/.github/blob/main/CODE_OF_CONDUCT.md)
