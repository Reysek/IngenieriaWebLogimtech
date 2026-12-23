# LogimBlood — Ingeniería Web LogimTECH

**LogimBlood** es el lenguaje y núcleo propio de LogimTECH Sistemas Web, reformado con la Contrariedad de Reysek Acosta (Edwin M. Acosta A., Tecámac, Estado de México).

## Contribuidor de la base de código

Este proyecto se construye sobre **Blood**, el lenguaje de sistemas de **Anomaly** (el equipo de OpenCode), citado aquí como contribuidor de la base de código:

- Repositorio original: https://github.com/anomalyco/blood
- Licencia: MIT, Copyright (c) 2026 Anomaly. El aviso completo vive en `LICENSE`.
- Blood aporta el lenguaje formal: tipos de refinamiento, efectos tipados (`needs` / `provide`), propiedad de memoria sin recolector de basura, tests de propiedad integrados y compilación a WebAssembly.

Sobre esa base, LogimTECH reforma el lenguaje con la **Contrariedad**: la prensa abstracta que respeta límites, alcanza magnitudes legibles, ordena el total y acelera la reducción. No es fractal. Una sola estructura subyacente sostiene el sistema.

## El núcleo

`nucleo/` es el paquete LogimBlood (`namespace logimblood`):

- `kappa(a) = a / (1 + |a|)` — la prensa abstracta. Imagen en el intervalo abierto (-1, 1), respeta límites y signo.
- `kappa2(a) = kappa(kappa(a))` — la forma meta κ∘κ.
- `prensa(a, veces)` — iteración de la prensa hacia κ_ω = 0.
- Geometría de valuación inmobiliaria: `distancia_m`, `rumbo_grados`, `orientacion`, `dentro_de_radio`, `tipo_predio`.
- 9 tests verdes, incluidos tests de propiedad: kappa nunca sale de (-1, 1) y todo rumbo cae en [0, 360).
- `logimblood.wasm` (11,000 bytes): el núcleo LogimBlood compilado a WebAssembly.

## En producción

El núcleo compilado corre hoy en los sistemas de valuación de LogimTECH:

- Motor de Colindancias — logimtech.com/colindancias
- Vías de Acceso — logimtech.com/viasacceso
- Equipamiento Urbano — logimtech.com/equipamiento

Cada sistema lo sirve como archivo estático junto a su JavaScript, con respaldo en JavaScript si un navegador bloquea WebAssembly. Ningún sistema depende de la red, el TLS ni la criptografía de Blood: solo del núcleo puro compilado.

## Compilar

Requiere Blood 0.0.20 o compatible.

```
cd nucleo
blood check
blood test
blood build --emit cdylib --target wasm32-unknown-unknown -o logimblood.wasm
```

## Dirección

Blood es el lenguaje formal que compila. La Contrariedad es la base matemática. LogimTECH es el sistema que lo usa. Este repositorio es donde el lenguaje se reforma con la Contrariedad hasta ser lenguaje propio: representación, conservación, simetría, ecuaridad y optimización como leyes del código, no solo del cálculo.

— Reysek Acosta, LogimTECH Sistemas Web

## Arquitectura de búsqueda sellada — 23 de diciembre de 2026

Sellada por Reysek Acosta: «Esa ya nunca se mueve, ya quedó.» No se cambia sin su palabra expresa.

1. Sin filtro de colonia: lo que sirve al valuador es el inmueble y las calles aledañas con orientación y distancia.
2. Una sola consulta por análisis, radio de 150 m, vialidades con nombre.
3. Proxy propio en el servidor (`api/streets.php`): verifica sesión, token y cupo antes de buscar.
4. Sin espejos en carrera y sin esperas largas: una consulta a Overpass con máximo de 10 segundos; si falla, respaldo de la API oficial de OpenStreetMap, máximo 10 segundos.
5. Caché propia de 30 días por zona: la búsqueda repetida responde desde el servidor, sin salir a internet.
6. La lógica geométrica vive en LogimBlood: distancia, rumbo, orientación, punto más cercano y distancia al segmento de cada calle.
7. JavaScript solo pide, dibuja el mapa y redacta; si el núcleo no carga, el respaldo en JavaScript mantiene el análisis.
8. El cupo se verifica antes y se descuenta después de un análisis exitoso.
