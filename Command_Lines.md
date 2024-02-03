Aquí pongo un resumen de las líneas de comando necesarias para cargar los juegos con los emuladores.

Más información se puede encontrar en:

  - https://www.gameex.info/forums/topic/15024-working-emulator-list-command-lines/
  - https://www.gameex.info/forums/topic/3-user-submitted-configs-map-files-wrappers-and-databases-uploads/

Claves:

  - `%ROM%`: Nombre completo del fichero la ROM; incluido directorio.
  - `%ROMNAMENOEXT%`: Nombre del fichero de la ROM, sin directorio ni extensión.

Esta lista no incluye emuladores que simplemente aceptan el siguiente formato para cargar un juego:

```
EjecutableEMU.exe "%ROM%"
```

Puesto que simple y llanamente funcionan sin más. Incluso si se arrastra la ROM encima del ejecutable o se tiene asociada la extensión con el programa al hacer doble click sobre la ROM la abrirá automáticamente.

## Sin línea de comandos

Estos emuladores no aceptan de ninguna forma definir la ROM a través de la línea de comandos:

  * NeoRage(X): Nunca lo soportó, aunque la verdad no deberías usarlo.

## Sin línea de comandos, pero...

Estos emuladores, a pesar de no aceptar cargar los juegos a través de la línea de comandos, tienen alguna otra forma para cargar el juego.

  * [Arculator](http://b-em.bbcmicro.com/arculator/index.html): Acorn Archimedes y derivados.
    * El archivo de configuración `arc.cfg` tiene una línea `disc_name_0 =` donde se puede asignar la imagen de disquete introducida en la primera unidad.
    * Sin embargo, como es de esperar, no ejecuta el juego directamente y hay que abrir el disco y ejecutarlo.

## Línea de comandos especial

Estos emuladores necesitan que los parámetros esten de alguna forma especial para cargar el juego y ejecutarlo.

  * MAME, MESS y derivados: Multisistema. 
    * De forma general: `MAME.exe %ROMNAMENOEXT%`
    * Para más detalles ver apartado especial.
  * Visual Pinball: Pinballs pseudo3D.
    * `VPinball905.exe -play -"%ROM%"
    * Si no se pone `-play` lo abre para editar.
    * Especial atención al guión `-` que precede al fichero de la ROM.
  
## MAME

MAME y su union con MESS merecen una mención especial.

Para recreativas es tan sencillo como: `MAME.exe %ROMNAMENOEXT%`

De la misma forma se cargan los demás sistemas cambiando el nombre del parámetro por la ROM del sistema como puede ser Atari 2600, Amstrad CPC, etc. Sin embargo, para cargar un juego en los sistemas depende del propio sistema los parámetros usados para tal efecto.

Por ejemplo, para cargar un juego de cartucho del Amstrad GX4000 se usaría la siguiente línea de comandos: `MAME.exe gx4000 -cart "%ROM%"` mientras que para cargar un disco de Amstrad CPC6128 se usa `MAME.exe cpc6128 -flop1 "%ROM%"`

Por tanto vemos que diferencia si el juego está en disco, cinta o cartucho. Y tiene al menos los siguiente parámetros al respecto:

  * Snapshot: `-dump`
  * Disco A: `-flop1`
  * Disco B: `-flop2`
  * Cinta: `-cass`
  * Cartucho: `-cart`

El nombre de fichero de la ROM va separado por un espacio.

## Por investigar

```
Laserdisc Daphne vldp -fullscreen -x 640 -y 480 -nohwaccel
Magnavox Odyssey 2 O2EMLauncher.exe "[ROMPATH]\[ROMFILE]"
MAME MameUI32.exe -nowindow -joy -skip_gameinfo
Mattel Intellivision Bliss.exe "[ROMPATH]\[ROMFILE]" -fullscreen
Nintendo 64 Project64.exe "[ROMPATH]\[ROMFILE]"
Nintendo Gameboy VisualBoyAdvance.exe "[ROMPATH]\[ROMFILE]"
Nintendo Gameboy Color VisualBoyAdvance.exe "[ROMPATH]\[ROMFILE]"
Nintendo Gamecube Dolphin.exe -e "[ROMPATH]\[ROMFILE]"
Nintendo GBA VisualBoyAdvance.exe "[ROMPATH]\[ROMFILE]"
Nintendo NES bsnes.exe "[ROMPATH]\[ROMFILE]"
Nintendo SNES bsnes.exe "[ROMPATH]\[ROMFILE]"
Nintendo Virtual Boy vbjin.exe "[ROMPATH]\[ROMFILE]"
Philips CDi Philips_Cd-i_Loader.exe "[ROMPATH]\[ROMFILE]"
Pinball (Future) FuturePinball.exe "[ROMPATH]\[ROMFILE]"
Pinball (Visual) VisualPinball.exe "[ROMPATH]\[ROMFILE]"
ScummVM scummvm.exe --fullscreen --joystick -p "C:\Games\ScummVM\roms\[ROM]" [ROM]
Sega Dreamcast chankast_launch.exe "[ROMPATH]\[ROMFILE]"
Sega Game Gear Fusion.exe -fullscreen "[ROMPATH]\[ROMFILE]"
Sega Master System Fusion.exe -fullscreen "[ROMPATH]\[ROMFILE]"
Sega Megadrive Fusion.exe -fullscreen "[ROMPATH]\[ROMFILE]"
Sega Saturn yabause.exe "[ROMPATH]\[ROMFILE]"
Sega SG1000 Fusion.exe -fullscreen "[ROMPATH]\[ROMFILE]"
Sony PSX psxfin.exe -f "[ROMPATH]\[ROMFILE]"
Spectrum fuse.exe -full-screen "[ROMPATH]\[ROMFILE]" (***WIP)
Vectrex ParaJVE_console.exe -GAME="[ROMPATH]\[ROMFILE]" -fullscreen=TRUE -menu=OFF
```

I am having issues/requests with the following above emulators though:

```
Laserdisc Need Panel images per game
Commodore 64 Swap Ports (Alt+J) - Cannot Set Button?
Commodore Amiga Need to set up 2 Player games keys
Philips CDi Need to set Fullsvcreen (Stretch) by default
Sinclair ZX Spectrum Cannot set Keys - WIP***
```

And these are the emulators I gave up trying to get working to my spec;

```
Amstrad CPC Exit doesn't close down Application (even though set in GameEx)
Apple 2 Not Fullscreen (F5) Tried -f -d <rom>
Acorn BBC Micro Doesn't Autorun / Cannot set Keys
Sony PSP MSVCP120.dll issue (Visual Studio bug)
Sony PS2 MSVCP120.dll issue (Visual Studio bug)
```

Amstrad CPC although exits, doesn't close down the actual application (still runs in background) WinApe issue maybe?

PSP/PS2 requires Visual Studio install which breaks my MAME gaming :( (see other thread) Otherwise these would work fine, apart from XArcade Joystick doesn't have enough buttons :(

Any suggestions/help/comments would be great!!!


| System | Category | Emulator | Command-line |
|:---|:--:|:---|:--- |
| Adobe Flash Games | Misc | SWF Opener | SWFOpener.exe "[ROMPATH]\[ROMFILE]" -full  |
| Atari 2600 | Console | MESS | mess.exe a2600 -cart "[ROMPATH]\[ROMFILE]"  |
| Atari 5200 | Console | MESS | mess.exe a5200 -cart "[ROMPATH]\[ROMFILE]"  |
| Atari 7800 | Console | MESS | mess.exe a7800 -cart "[ROMPATH]\[ROMFILE]"  |
| Atari Jaguar | Console | Project Tempest1 |  |
| Atari Jaguar CD | Console | Project Tempest1 |   |
| Atari Lynx | Handheld | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]"  |
| Bally Astrocade | Console | MESS | mess.exe astrocde -cart "[ROMPATH]\[ROMFILE]"  |
| Bandai Wonderswan | Handheld | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]"  |
| Bandai Wonderswan Color | Handheld | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]"  |
| Capcom Play System 3 | Arcade | CPS3 Emulator | emulator.exe [ROM]  |
| Coleco Colecovision | Console | MESS | mess.exe coleco -cart "[ROMPATH]\[ROMFILE]" |
| CVT Mega Duck/Cougar Boy | Handheld | MESS | mess.exe megaduck -cart "[ROMPATH]\[ROMFILE]"  |
| Entex Adventure Vision | Handheld | MESS | mess.exe advision -cart "[ROMPATH]\[ROMFILE]"  |
| Farchild Channel F | Console | MESS | mess.exe channelf -cart "[ROMPATH]\[ROMFILE]"  |
| GamePark GP32 | Handheld | GeePee321 |   |
| GCE Vectrex | Console | ParaJVE2 | ParaJVE.exe -Game=[ROM] -Fullscreen=TRUE -Menu=OFF -NoSplash |
| Hartung Game Master | Handheld | MESS | mess.exe gmaster -cart "[ROMPATH]\[ROMFILE]" |
| Magnavox Odyssey 2 | Console | O2EM | o2em.exe "[ROMPATH]\[ROMFILE]" -fullscreen |
| Mattel Intellivision | Console | Bliss | Bliss.exe "[ROMPATH]\[ROMFILE]" -fullscreen |
| MGT Sam Coupe | Computer | SimCoupe | SimCoupe.exe -disk1 "[ROMPATH]\[ROMFILE]" -autoboot yes |
| Microsoft Windows | Computer | Microsoft Windows | ""[ROMPATH]\[ROMFILE]"" |
| MSX Home Computer | Computer | blueMSX | blueMSX.exe /machine "MSX" /fullscreen /rom1 "[ROMPATH]\[ROMFILE]" |
| MSX2 Home Computer | Computer | blueMSX | blueMSX.exe /machine "MSX2" /fullscreen /rom1 "[ROMPATH]\[ROMFILE]" |
| Namco System 22 | Arcade | Viva Nonno1 |   |
| NEC SuperGrafx | Console | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]" |
| NEC TurboGrafx 16 | Console | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]" |
| NEC TurboGrafx-CD | Console | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]" |
| Nintendo DS | Handheld | No$gba | no$zoomer.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo Famicom Disk System | Console | Nestopia | nestopia.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo GameBoy | Handheld | VisualBoyAdvance | VisualBoyAdvance.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo GameBoy Advance | Handheld | VisualBoyAdvance | VisualBoyAdvance.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo GameBoy Color | Handheld | VisualBoyAdvance | VisualBoyAdvance.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo Gamecube | Console | Dolphin | Dolphin.exe -e "[ROMPATH]\[ROMFILE]" |
| Nintendo N64 | Console | Project64 | Project64.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo NES | Console | Nestopia | nestopia.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo Pokemon Mini | Handheld | Minimon1 |   |
| Nintendo SNES | Console | ZSNES | zsnesw.exe "[ROMPATH]\[ROMFILE]" |
| Nintendo Wii | Console | Dolphin | Dolphin.exe -e "[ROMPATH]\[ROMFILE]" |
| Panasonic 3DO | Console | FreeDO1 |   |
| Philips Videopac+ | Console | O2EM | o2em.exe "[ROMPATH]\[ROMFILE]" -fullscreen -g7400 |
| Pinball - Future Pinball | Pinball | Future Pinball | "Future Pinball.exe" /Open "[ROMPATH]\[ROMFILE]" /Play /Exit |
| Pinball - Visual Pinball | Pinball | Visual Pinball | vpinball905.exe -play -"[ROMPATH]\[ROMFILE]" |
| Sega 32X | Console | Kega Fusion | Fusion.exe -32x -fullscreen "[ROMPATH]\[ROMFILE]" |
| Sega Game Gear | Handheld | Kega Fusion | Fusion.exe -gg -fullscreen "[ROMPATH]\[ROMFILE]" |
| Sega Genesis | Console | Kega Fusion | Fusion.exe -gen -fullscreen "[ROMPATH]\[ROMFILE]" |
| Sega Master System | Console | Kega Fusion | Fusion.exe -sms -fullscreen "[ROMPATH]\[ROMFILE]" |
| Sega Model 2 | Arcade | Model 2 Emulator | emulator.exe [ROM] |
| Sega PICO | Console | Kega Fusion | Fusion.exe -md -fullscreen "[ROMPATH]\[ROMFILE]" |
| SNK Neo-Geo | Console | Nebula | nebula.exe [ROM] |
| SNK Neo-Geo CD | Console | Nebula | nebula.exe neocd |
| SNK Neo-Geo Pocket | Handheld | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]" |
| SNK Neo-Geo Pocket Color | Handheld | Mednafen | mednafen.exe -fs 1 "[ROMPATH]\[ROMFILE]" |
| Sony Playstation | Console | ePSXe | ePSXe.exe -nogui |
| Sony PocketStation | Handheld | PKEmu1 |   |
| Console | Kega Fusion | Fusion.exe -fullscreen "[ROMPATH]\[ROMFILE]" |
| VTech CreatiVision | Console | MESS | mess.exe crvision -cart "[ROMPATH]\[ROMFILE]" |
| Watara Supervision | Handheld | MESS|  |