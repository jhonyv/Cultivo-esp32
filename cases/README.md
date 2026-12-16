# Cajas para imprimir

STL listos en [`stl/`](stl). Se generan con `build.py` (Python): todas las medidas están arriba de cada caja y se pueden tocar sin romper nada.

```
pip install "manifold3d<4" trimesh numpy matplotlib
python cases/build.py                    # versión de 4 relés por carpa (RJ45)
RELAY_LINK=gx20 python cases/build.py    # caja de control para la versión de 8 por carpa (GX20)
```

| Pieza | Cant. | Medidas | Qué tiene |
|---|---|---|---|
| `caja-control.stl` | 1 | 162 × 139 × 47 mm | Placa de 9 × 7 cm con el ESP32 y el DS3231. Frente: RJ45 SENSORES 1 y 2. Atrás: RJ45 RELES 1 y 2. Derecha: jack de 5 V. Izquierda: USB. Orejas para atornillar. |
| `caja-control-tapa.stl` | 1 | 134 × 139 × 5 mm | Grabada "CULTIVO". |
| `cajita-carpa.stl` | 2 | 134 × 74 × 35 mm | Una por carpa. Abajo: RJ45, 3 JST XH de 4 (sensores I2C) y 2 JST XH de 3 (suelo). Espalda: ranuras para precintos al parante y 2 agujeros para tornillo. |
| `cajita-carpa-tapa.stl` | 2 | 134 × 74 × 5 mm | |
| `placa-keystone.stl` | 2 | 40 × 30 × 2 mm | Para la caja de potencia de cada carpa: le hacés un agujero de unos 20 × 22 mm, atornillás la placa por fuera y el keystone traba en ella. |
| `base-reles-6.stl` | 1 | 128 × 57 × 10 mm | Base para el módulo de 6 relés (103,5 × 52,5 mm). La placa entra a presión entre 4 esquinas en L + 2 apoyos al medio, queda 5 mm sobre el piso (lugar para las soldaduras). Orejas con agujero de 3,4 mm para atornillar a la caja estanca, o pegala con cinta doble faz. |
| `base-esp32.stl` | 1 | 73 × 31 × 21 mm | Base para el ESP32 de 26 × 48 mm (tipo NodeMCU-32S). Lo levanta 16 mm para que entren cables Dupont en los pines de abajo; los costados quedan libres para sacar los cables y el USB. Mismas orejas. |
| `tapa-utp.stl` | 1 por agujero | Ø 34 × 4,5 mm | Tapón para un agujero de 27,5 mm de la caja estanca: entra 2,5 mm (Ø 27,0) y apoya con un labio de Ø 34 × 2 mm por fuera. Calado de 14,8 × 20,3 mm para la ficha UTP (14,5 × 20 + juego). Se pega con silicona abajo del labio y alrededor de la ficha. |
| `tapa-utp-keystone.stl` | opcional | Ø 34 × 4,5 mm | Igual, pero con el calado estándar de 15 × 16,6 mm en un panel de 2 mm para que un keystone RJ45 trabe solo (se mete desde adentro de la caja). |

## Impresión

- **PETG** (aguanta mejor la humedad de la carpa que el PLA), 0,2 mm, 3 perímetros, 20 % de relleno, sin soportes.
- Cajas con el piso en la cama; tapas con la cara lisa en la cama.
- Tapas: 4 tornillos autorroscantes M3 × 10 por caja. Placas perforadas: M2,5 × 6.
- Bases: se imprimen tal cual salen (piso en la cama). Si la placa entra floja o no entra, tocá `BOARD_FIT` (juego por lado) o `SNAP` (la pestañita que la traba) en `build.py`. Altura bajo la placa: `RELAY6_UNDER` y `ESP_UNDER` (si soldás los cables al ESP32, bajala a 10). Los apoyos del medio del módulo de relés se sacan con `RELAY6_MID = False` si chocan con alguna soldadura.
- Tapas UTP: labio en la cama. Si la ficha no entra, subí `UTP_JACK_FIT`; si el tapón entra flojo o no entra, tocá `GROMMET_FIT`; si la pared de la caja es más gruesa que 2,5 mm, subí `GROMMET_PLUG_H`.
- Imprimí primero una cajita y probá el keystone y los JST. Si algo entra justo, se corrige en las medidas de arriba de `build.py` (`KEYSTONE`, `JST_XH_WIN`, `DC_JACK_D`).

El cableado de cada ficha está en [docs/hardware.md](../docs/hardware.md).
