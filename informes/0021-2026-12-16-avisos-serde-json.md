# 0021 — Avisos de seguridad en `serde_json` y crates retirados

- **Fecha:** 2026-12-16
- **Fase:** transversal (mantenimiento de dependencias)
- **Commits:** commit «Update serde_json, serde and pin-project-lite in Cargo.lock» (PR hacia `main`)

## Resumen
La revisión semanal de la CI en `main` falla desde el 7-12-2026. Antes, el 30-11, pasaba. Solo falla el job `cargo-deny`, en el apartado `advisories`. El código no había cambiado: se publicaron avisos nuevos contra versiones fijadas en `Cargo.lock`. Por la misma razón fallaban los cuatro pull requests abiertos de Dependabot (#18, #20, #21 y #22). Se corrige actualizando solo el `Cargo.lock`.

## Cambios
- **`Cargo.lock`** (ningún `Cargo.toml` cambia):
  - `serde_json` 1.0.154 → 1.0.157. Corrige tres vulnerabilidades:
    - **RUSTSEC-2026-0649:** al deserializar `RawValue` desde un `Map` no se valida que el contenido sea un único valor JSON.
    - **RUSTSEC-2026-0650:** una entrada maliciosa con `RawValue` se salta el límite de anidamiento de 128 y puede desbordar la pila.
    - **RUSTSEC-2026-0659:** deserializar un mapa con clave `bool` puede provocar comportamiento indefinido si una clave empieza por un carácter no ASCII.
  - `serde`, `serde_core` y `serde_derive` 1.0.229 → 1.0.230. La versión 1.0.229 se retiró de crates.io (*yanked*).
  - `pin-project-lite` 0.2.18 → 0.2.19. También estaba retirada.

## Decisiones
- **Impacto real bajo, pero se corrige ya.** El proyecto no usa `RawValue` ni mapas con clave `bool`, y el native host todavía no lee JSON. Aun así, la regla del proyecto es que cargo-deny no informe de nada. Además, `serde_json` será la puerta de entrada de los mensajes del navegador en la Fase 3.
- **Solo se actualizan los paquetes afectados** (`cargo update -p serde_json -p serde -p pin-project-lite`), sin un `cargo update` general. Así el cambio es pequeño y fácil de revisar. El resto de actualizaciones llega por los pull requests de Dependabot.
- **No se añaden excepciones en `deny.toml`:** hay versión corregida, así que se actualiza.

## Verificación
- **Entorno:** Linux, Rust 1.100.0 (la versión fijada).
- **Comprobaciones:**
  - `cargo fmt --all --check`: sin errores.
  - `cargo clippy --workspace --all-targets -- -D warnings`: sin avisos.
  - `cargo test --workspace`: 164 tests, todos correctos (1 ignorado, como antes).
- **`cargo deny --locked check`** (cargo-deny 0.22.3):
  - Antes: `advisories FAILED` (3 vulnerabilidades y 4 crates retirados).
  - Después: `advisories ok, bans ok, licenses ok, sources ok`.
- **CI del pull request:** en verde antes de fusionar.

## Pendiente / siguientes pasos
- **PRs de Dependabot #18, #20, #21 y #22:** cuando cada uno se actualice sobre `main`, debería pasar cargo-deny.
  - #20 (`windows-sys` 0.61 → 0.101) es un salto grande: toca las llamadas `unsafe` aprobadas de `platform/src/windows.rs`. Revisarlo con cuidado y probarlo a mano en Windows antes de fusionarlo.
- Sigue pendiente la prueba manual en Windows del flujo de auto-type (Fase 2).
