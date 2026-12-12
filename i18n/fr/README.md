# bezotcorp-time

[English](../../README.md) · **Français**

Abstractions d’horloges, horloges de test, durées, délais entre tentatives et délais d’expiration asynchrones.

## Installation

```toml
[dependencies]
bezotcorp-time = "0.1.0"
```

## Exemple

```rust
use bezotcorp_time::TimeSpan;

let duration = TimeSpan::from_millis(2500);

assert_eq!(duration.as_secs(), 2);
assert_eq!(duration.as_duration().as_millis(), 2500);
```

## Fonctionnalités

- Abstraire l’accès au temps avec le trait `Clock`.
- Utiliser `SystemClock` pour l’horloge système.
- Utiliser `FakeClock` pour les tests contrôlés.
- Représenter les durées avec `TimeSpan`.
- Représenter les instants monotones avec `MonoInstant`.
- Gérer les délais entre tentatives avec `Backoff`.
- Appliquer des délais d’expiration asynchrones avec `with_timeout`.
- Obtenir des horodatages et des constantes de durée.

## Documentation

- [Documentation](../../documentation/TOC.md)

## Licence

[Apache-2.0](../../LICENSE)
