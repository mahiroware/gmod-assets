# gmod-assets

Assets para scripts de StarfallEx (Garry's Mod), pensados para cargarse con `http.get` desde el link raw.

## chaser/chaser_wheel.txt

Llanta **Work VS-KF** con neumático, en formato OBJ (texto) para `mesh.createFromObj`.

- Ejes Source: Z arriba, eje de giro = Y, cara exterior = +Y. Escala real: radio de la goma 13.0, ancho 11.2.
- Grupos (`g`): `face` (cara / rayos, gunmetal), `rim`, `rim2` (barril y labio, cromo), `tire`, `tread` (goma), `nutz`, `cap`, `lugnut`.
  Cada grupo tiene menos de 20.000 triángulos (límite de vértices por malla).
- Link raw: `https://raw.githubusercontent.com/mahiroware/gmod-assets/main/chaser/chaser_wheel.txt`

### Créditos y licencia

Modelo original: **"Work VS-KF" por gunis.david** (Sketchfab), licencia
[Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
Cambios: convertido a ejes de Source, dividido en grupos por pieza (cara y labio separados), se quitaron vértices sin usar
y se corrigió el orden de 11 caras invertidas.

## civic/

Honda Civic 3ra gen "Kanjo" para el chip `starfall/civic` (sistema de autos de badd).

- `civic_wheel.txt`: rueda OBJ (eje de giro = Y, cara exterior = +Y, radio 11.40). Grupos `tire`, `face` (llanta SSR), `cap`, `disc`, `caliper`, `caliper_m` (pinza espejada para el lado derecho).
- `civic_steeringwheel.txt`: volante OBJ (X = eje de la columna hacia el conductor). Grupos `rim`, `spokes`, `hub`, `logo`, `bolts`.
- `idle.ogg`, `low.ogg`, `mid.ogg`, `high.ogg`: loops de motor de 4 s en mono, normalizados a -10 dB (ref. ~1030 / 3660 / 6120 / 7220 rpm). `backfire_1..4.ogg`: estallidos del escape (del mod). `backfire_street_1..4.ogg`: estallidos "street" de badd (los que usa el chip). `horn.ogg` (bocina en loop), `blowoff.ogg` (flutter del turbo).

### Créditos

Sacado del mod de Assetto Corsa "Honda Civic Kanjo Hellspec V2" (D1ablO / Hellspec, v2.0.1 por ACTK; sonido por gaya factory).
Convertido a ejes de Source; los sonidos se recortaron y pasaron a loops. Los derechos son de sus autores.

## r32/

Nissan Skyline GT-R R32 para el chip `starfall/r32` (sistema de autos de badd).

- `r32_wheel.txt`: rueda OBJ (eje de giro = Y, cara exterior = +Y, radio 11.21, sin camber: lo pone el chip). Grupos `tire`, `face` (llanta Rays TE37), `cap`, `disc`, `caliper`, `caliper_m` (pinza espejada para el lado derecho).
- `r32_steeringwheel.txt`: volante OBJ (X = eje de la columna hacia el conductor). Grupos `rim`, `spokes`, `hub`, `logo`, `bolts`.
- `idle.ogg`, `low.ogg`, `mid.ogg`, `high.ogg`: loops de motor (RB26) de 4 s en mono, normalizados a -10 dB (ref. ~690 / 3180 / 5630 / 6140 rpm). `backfire_1..4.ogg`: estallidos del mod; `backfire_1..4_fx.ogg`: los mismos en 4 tramos de 1.5 s (seco / apagado de frente / lejos con eco / tras pared), los que usa el chip. `blowoff.ogg` (BOV), `turbo.ogg` (silbido del turbo sintetizado, loop de 1.8 kHz + aire), `horn.ogg` (bocina del mod). v2: loops 10 dB mas fuertes (-9 dB con limitador).

### Créditos

Sacado del mod de Assetto Corsa "Nissan Skyline GTR R32 hellspec" (modelo de Kaiser y Trawa, sonido amafmod, física y gomas D1ablO / Hellspec).
Convertido a ejes de Source; los sonidos se recortaron y pasaron a loops. Los derechos son de sus autores.

## scp513/

Campana SCP-513 para el chip `starfall/05_SCP_Entidades/scp-513.txt`.

- `bell1.ogg`: la campana cuando la tocan. `bell2.ogg`, `bell3.ogg`: el sonido de cuando descubris a SCP-513-1 (el chip elige uno al azar).
- `pickitem.ogg`: ruido de metal al agarrar o golpear la campana (`SFX/Interact/PickItem2.ogg`, el sonido del item 513 en el juego).
- `horror1..4.ogg`: golpes de susto cuando ves a SCP-513-1 (`SFX/Horror/Horror5, 7, 9, 10.ogg`).
- `handsymbol.png`: la mano que aparece al mirar la campana (`GFX/handsymbol.png`, 256x256).

### Créditos y licencia

Sonidos de **SCP - Containment Breach** (Undertow Games), licencia
[Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/).
Sin cambios, solo renombrados. Basado en SCP-513 de la SCP Wiki.
