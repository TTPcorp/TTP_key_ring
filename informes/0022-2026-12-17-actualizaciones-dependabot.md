# 0022 — Actualizaciones de dependencias de Dependabot (diciembre de 2026)

- **Fecha:** 2026-12-17
- **Fase:** transversal (mantenimiento de dependencias)
- **Commits:** merges de los pull requests #18, #21 y #24 de Dependabot; este informe va en un pull request propio

## Resumen
Tras arreglar cargo-deny en `main` (informe 0021) se fusionan tres pull requests de Dependabot. Todos son versiones menores o parches, y todos con la CI completa en verde. Dependabot no añade informes, así que este los recoge.

## Cambios
- **#24, crates de Cargo** (solo `Cargo.lock`). Sustituye al #22, que Dependabot cerró:
  - `rand` 0.10.4 → 0.10.5
  - `zxcvbn` 3.1.1 → 3.1.2
  - `tauri` 2.12.7 → 2.13.1
  - `tauri-build` 2.7.6 → 2.8.1
- **#21, npm** (`app/package.json` y `app/package-lock.json`):
  - `@tauri-apps/api` 2.12.5 → 2.13.0
  - `@tauri-apps/cli` 2.12.6 → 2.13.1
  - `svelte` 5.59.1 → 5.61.0
  - `@sveltejs/vite-plugin-svelte` 7.3.2 → 7.3.3
  - `svelte-check` 4.7.8 → 4.8.0
  - `vite` 8.3.8 → 8.4.2
- **#18, GitHub Actions** (`.github/workflows/ci.yml`):
  - `actions/setup-node` 7.1.0 → 7.2.0, fijada a un SHA completo como exige la regla del proyecto.

## Decisiones
- **Se fusionan sin cambios** porque son versiones menores o parches, todas de proveedores ya aprobados, sin dependencias ni licencias nuevas.
- **#21 se actualizó con un merge de `main`** sobre su rama, sin rebase. La protección de `main` exige que la rama esté al día, y se había quedado atrás al fusionar los otros dos.
- **#20 (`windows-sys` 0.61 → 0.101) se deja abierto a propósito.** Es un salto grande y toca las llamadas `unsafe` aprobadas de `platform/src/windows.rs`: auto-type, atajo global y sesión bloqueada. Que compile no prueba que el teclado simulado siga funcionando. Se fusionará tras la prueba manual en Windows del responsable del proyecto.

## Verificación
- **CI de cada pull request en verde antes de fusionar:** rustfmt, clippy y tests (Windows y Linux), cargo-deny y frontend (svelte-check, build y `npm audit`).
- **Rama del informe:** sobre el `main` resultante, en Linux con Rust 1.100.0:
  - `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings` y `cargo test --workspace`: sin errores.
  - `cargo deny --locked check`: sin errores.
  - En `app/`: `npm ci`, `npm audit --audit-level=low`, `npm run check` y `npm run build`, sin errores.

## Pendiente / siguientes pasos
- **#20:** prueba manual en Windows en su rama (los pasos del informe 0019 y bloqueo de sesión del 0013). Si todo funciona igual que en `main`, fusionarlo.
- **Prueba manual en Windows del auto-type en `main`:** también comprueba Tauri 2.13 en la práctica.
