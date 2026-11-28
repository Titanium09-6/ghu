# Arsenal: Armas — mod para Minecraft Java 1.20.1 (Fabric)

12 armas con modelos 3D hechos de bloques, cada una con su propia munición.
Necesitas **Fabric Loader** y **Fabric API** (0.92.x para 1.20.1).

## Cómo sacar el .jar (con GitHub, igual que tus otros mods)

1. En GitHub crea un repositorio nuevo (por ejemplo `arsenal-armas`).
2. Pulsa **Add file → Upload files** y arrastra estas dos cosas de la carpeta que descomprimiste:
   - la carpeta **`.github`**
   - el archivo **`proyecto.zip`** (NO lo descomprimas; GitHub lo descomprime solo al compilar)
3. Pulsa **Commit changes**.
4. Ve a la pestaña **Actions** y espera a que "Compilar mod" salga en verde (unos 3-5 minutos).
5. Entra a esa ejecución y abajo en **Artifacts** descarga `arsenal-armas-jar`.
   Dentro viene `arsenal-armas-1.0.0.jar`: ponlo en `.minecraft/mods` junto con Fabric API.

Si sale en rojo, abre el paso que falló y copia el error para arreglarlo.

## Controles

| Acción | Tecla |
|---|---|
| Disparar | Clic derecho (en las automáticas, mantenlo presionado) |
| Recargar | **R** (se puede cambiar en Opciones → Controles → "Arsenal: Armas") |
| Apuntar con zoom | Agacharse (Shift) con el Rifle Francotirador (mira telescópica) o el Rifle de Asalto |

* Las armas recién crafteadas vienen **vacías**: al disparar empiezan a recargar solas si llevas la munición.
* La barrita debajo del arma en el inventario muestra cuántas balas quedan en el cargador.
* Junto a la barra rápida verás las balas del cargador y cuántas llevas de repuesto.
* En creativo no se gasta munición del inventario.
* Si cambias de arma mientras recargas, la recarga se cancela.

## Las 12 armas

| Arma | Munición | Daño | Cargador | Especial |
|---|---|---|---|---|
| Pistola | Balas 9mm | 2.5 ❤ | 12 | Ligera y precisa |
| Revólver Magnum | Bala Magnum .44 | 5.5 ❤ | 6 | Mucho retroceso |
| Escopeta | Cartucho de Escopeta | 1.75 ❤ × 8 perdigones | 6 | Brutal de cerca |
| Metralleta | Balas de Subfusil | 1.75 ❤ | 32 | Automática, 10 disparos/s |
| Rifle de Asalto | Bala de Rifle 7.62 | 3 ❤ | 30 | Automático, zoom ligero |
| Rifle Francotirador | Bala de Francotirador .50 | 14 ❤ | 5 | Mira telescópica, rayas naranja/negro |
| Bazuca | Cohete | 7 ❤ + explosión | 1 | Cohete explosivo |
| Lanzagranadas | Granada 40mm | 4 ❤ + explosión | 6 | Granadas en arco |
| Lanzallamas | Tanque de Combustible (50 llamaradas c/u) | 1.25 ❤ + fuego | 100 | Prende enemigos y bloques |
| Pistola de Agua | Cápsula de Agua (40 chorros c/u) | 0.5 ❤ (+3 ❤ a Endermans, Blazes…) | 80 | Empuja, apaga fuego, convierte lava en obsidiana |
| Criorifle | Cristal de Hielo (2 tiros c/u) | 3.5 ❤ | 10 | Ralentiza, congela el agua, deja nieve |
| Cañón Tesla | Celda de Energía (2 tiros c/u) | 5 ❤ + rayo | 4 | Invoca un rayo donde impacta |

El tooltip de cada arma dice qué munición usa, y el tooltip de cada munición dice qué armas la usan.

## Cambiar qué balas usa cada arma (y todo lo demás)

La primera vez que abras el juego se crea el archivo **`.minecraft/config/arsenal-armas.json`**.
Ahí cada arma tiene su apartado. Por ejemplo, para que la pistola use flechas normales:

```json
"pistola": {
  "municion": "minecraft:arrow",
  "dano": 5.0,
  "cadencia_ticks": 6,
  "cargador": 12,
  ...
}
```

* `municion`: el ID de cualquier ítem (del mod o de Minecraft).
* `dano`: daño por bala (2 = 1 corazón).
* `cadencia_ticks`: espera entre disparos (20 ticks = 1 segundo).
* `cargador`, `recarga_ticks`, `tiros_por_municion`, `velocidad`, `dispersion`, `proyectiles`, `automatica`, `retroceso`, `potencia_explosion`, `zoom`.
* Opciones generales: `explosivos_rompen_bloques`, `lanzallamas_prende_bloques`, `balas_rompen_vidrio`, `agua_convierte_lava`, `hielo_congela_agua`, `multiplicador_dano`, `municion_infinita`, `mostrar_hud`.

Guarda el archivo y reinicia el juego para aplicar los cambios. Si lo rompes, bórralo y se vuelve a crear.

## Recetas

Cada letra es un hueco de la mesa de crafteo; `[ ]` es un hueco vacío.

**Pistola** (x1)
    [I] [I] [I]
    [ ] [R] [I]
    I = Lingote de hierro; R = Redstone

**Revólver Magnum** (x1)
    [I] [I] [I]
    [D] [G] [R]
    [ ] [P] [ ]
    D = Lingote de oro; G = Pólvora; I = Lingote de hierro; P = Tablones (cualquiera); R = Redstone

**Escopeta** (x1)
    [I] [I] [ ]
    [P] [I] [R]
    [ ] [G] [P]
    G = Pólvora; I = Lingote de hierro; P = Tablones (cualquiera); R = Redstone

**Metralleta** (x1)
    [I] [I] [I]
    [I] [G] [R]
    [ ] [I] [ ]
    G = Pólvora; I = Lingote de hierro; R = Redstone

**Rifle de Asalto** (x1)
    [I] [B] [I]
    [P] [R] [G]
    [ ] [ ] [P]
    B = Bloque de hierro; G = Pólvora; I = Lingote de hierro; P = Tablones (cualquiera); R = Redstone

**Rifle Francotirador** (x1)
    [S] [ ] [ ]
    [I] [B] [I]
    [ ] [R] [P]
    B = Bloque de hierro; I = Lingote de hierro; P = Tablones (cualquiera); R = Redstone; S = Catalejo

**Bazuca** (x1)
    [I] [I] [I]
    [T] [ ] [R]
    [I] [I] [I]
    I = Lingote de hierro; R = Redstone; T = TNT

**Lanzagranadas** (x1)
    [B] [I] [I]
    [G] [R] [T]
    [ ] [P] [ ]
    B = Bloque de hierro; G = Pólvora; I = Lingote de hierro; P = Tablones (cualquiera); R = Redstone; T = TNT

**Lanzallamas** (x1)
    [F] [I] [I]
    [Z] [R] [L]
    [ ] [I] [ ]
    F = Mechero; I = Lingote de hierro; L = Cubeta de lava; R = Redstone; Z = Vara de blaze

**Pistola de Agua** (x1)
    [ ] [H] [H]
    [W] [R] [H]
    [ ] [H] [ ]
    H = Fragmento de prismarina; R = Redstone; W = Cubeta de agua

**Criorifle** (x1)
    [K] [K] [K]
    [A] [I] [R]
    [ ] [ ] [I]
    A = Diamante; I = Lingote de hierro; K = Hielo compacto; R = Redstone

**Cañón Tesla** (x1)
    [C] [Y] [C]
    [I] [X] [R]
    [ ] [ ] [I]
    C = Lingote de cobre; I = Lingote de hierro; R = Redstone; X = Bloque de redstone; Y = Pararrayos

**Balas 9mm** (x16)
    [N] [ ] [ ]
    [G] [ ] [ ]
    [C] [ ] [ ]
    C = Lingote de cobre; G = Pólvora; N = Pepita de hierro

**Bala Magnum .44** (x8)
    [I] [ ] [ ]
    [G] [ ] [ ]
    [C] [ ] [ ]
    C = Lingote de cobre; G = Pólvora; I = Lingote de hierro

**Cartucho de Escopeta** (x8) — sin forma: Papel, Pólvora, Pepita de hierro, Tinte rojo

**Balas de Subfusil** (x24)
    [N] [N] [ ]
    [G] [C] [ ]
    C = Lingote de cobre; G = Pólvora; N = Pepita de hierro

**Bala de Rifle 7.62** (x16)
    [C] [ ] [ ]
    [G] [ ] [ ]
    [I] [ ] [ ]
    C = Lingote de cobre; G = Pólvora; I = Lingote de hierro

**Bala de Francotirador .50** (x4)
    [C] [ ] [ ]
    [G] [ ] [ ]
    [G] [ ] [ ]
    C = Lingote de cobre; G = Pólvora

**Cohete** (x2)
    [ ] [I] [ ]
    [I] [T] [I]
    [I] [G] [I]
    G = Pólvora; I = Lingote de hierro; T = TNT

**Granada 40mm** (x4)
    [ ] [N] [ ]
    [I] [T] [I]
    [ ] [I] [ ]
    I = Lingote de hierro; N = Pepita de hierro; T = TNT

**Tanque de Combustible** (x1)
    [I] [Q] [I]
    [I] [O] [I]
    [I] [I] [I]
    I = Lingote de hierro; O = Carbón o carbón vegetal; Q = Polvo de blaze

**Cápsula de Agua** (x4)
    [ ] [V] [ ]
    [V] [W] [V]
    [ ] [V] [ ]
    V = Vidrio; W = Cubeta de agua

**Cristal de Hielo** (x4) — sin forma: Hielo compacto, Bola de nieve, Bola de nieve

**Celda de Energía** (x2)
    [ ] [C] [ ]
    [C] [R] [C]
    [C] [R] [C]
    C = Lingote de cobre; R = Redstone