# AGENTS.md

Hijo `-arch` de [pj-template-arch](https://github.com/robert-flo/pj-template-arch) en modo
dependencia: la plantilla genera el Makefile, `pa`, `.gitignore`, los scripts
(check_upstream, publicar, update-local, update_package) y los workflows (cron de update
`25 6 * * *`, ci, caller de sync); `./pa` regenera y valida. Lo versionado propio del hijo:
`paquete.yml` (pkgname, fuente, canal, template_ref), `PKGBUILD`, `.SRCINFO`, `tests/`,
`README.md`, `AGENTS.md` y el launcher `shared_dir` que `package()` instala en `/usr/bin`.

Fuente del paquete: robert-flo/pj-domina-rf-shared_dir, anclada a su último tag estable
vN.N (hoy v0.3.0). El contenido previo a la estandarización vive en la rama `legacy`
(solo lectura).

Comandos del hijo:
- `./pa check` con PJ_TEMPLATE_DIR apuntando a un checkout de la plantilla: gates completos.
- `bash tests/test-upstream-automation.sh`: contrato del ciclo upstream sin red (mocks de gh/curl/jq).
- `bash tests/test-package-install.sh`: simula package() contra la fuente del tag y verifica el payload.
- `tests/validate-local-install.sh` y `tests/validate-release-archive.sh`: validadores manuales
  con docker (en CI saltan con SKIP: no hay docker).
