# Translation Table

This file contains the original Spanish content from `Leeme.txt` and its English translation. The original file has been removed per documentation standards.

---

## Original Spanish (Leeme.txt)

```
Weiss Schnee v 2.6
Este es mi segundo char del Juego Blazblue Cross Tag Battle y la segunda del team RWBY

Actualizacion v 1.3
-se agregaron mas combos (con ataques normales especiales y supers)
-se corrigieron algunos combos que se hacian en el suelo y agachado
-se cambiaron de posicion algunas cajas de colision de algunos ataques normales 
-los helpers del ataque "Ice pillar" ya no crea mas clones de Weiss cuando son golpeados por proyectiles
-el golpe pesado en el aire ahora lanza al oponente a mayor distancia y cuando Weiss cae al suelo con ese ataque puede ser cancelado en el momento justo para hacer un combo con B o un super  

Actualizacion v 1.8
-Se cambiaron los tiempos y cajas de colision en algunas animaciones. 
-Se agregaron los efectos que faltaban.
-Se cambiaron las propiedades de algunos golpes crear mas variedad en los combos y evitar algunos infinitos.
-Ice pillar ahora se destruye con cualquier ataque sin crear clones de Weiss.
-Se agregaron mas sonidos del char.
-Se agregaron los ataques: Twisting,Piercing,Piroutte (por el momento se pueden usar en cualquier momento sin usar los circulos magicos). 
-Se arreglo el problema con los explods en mugen 1.0.
-Se cambiaron el tamaño de algunos explods.
-El agarre normal se puede cancelar para hacer combos.
-Se corrigieron algunos combos y se agregaron los que faltaban.
Etc

Actualizacion v 2.0
-Ahora el personaje tiene tag system.
-Ahora el personaje tiene IA.
-Ahora el personaje tiene voz en Japones.
-Se cambiaron los tiempos y cajas de colision en algunas animaciones.
-Se mas efectos los efectos que faltaban.
-Se corrigieron los errores con los explods en mugen 1.0.
-Se cambiaron los nombres de los ataques en las animaciones del personaje.
-Se corrigio el error en el ataque Glyph Dash Strike ahora Weiss no se mueve atras del oponente cuando ataca si este esta en el suelo.
-Se aumento la distancia del ataque Snow Flurry.
-Se agregaron sonidos de corte.
-Los glyphs del ataque Ice Shard ahora son helpers y aparecen en la pantalla si estan cerca de la pared en los escenarios (incluso en la version EX), tambien se cambiaron el atamaño y la distancia de los glyphs.
-Los helpers del ataque Ice pillar ahora ya no los puede mover el oponente y funcionan casi igual como en el juego original.
-Se cambiaron los efectos cuando son destruidos los helpers del ataque Ice pillar.
-Se aumento la distancia de la patada en el combo con el boton Ax3 como en la ultima actualizacion del juego original.
-Se aumento ligeramente la distancia en el primer ataque con el boton B.
-Se cambiaron los ataques que hace al correr tanto con el boton A como el B.
-El ataque normal con el boton C cuando cae al suelo ahora tiene cajas de colision.  
-Se mejoro el astral heat de Weiss, se cambiaron los tiempos en algunas animaciones y la distancia entre el personaje tiene mas efectos.
-Se corrigio la posicion del explod cuando se detiene al correr. 
-Ahora Weiss puede realizar combos cuando termina el ataque Snowfall al caer al suelo y se redujo ligeramente el tiempo en las animaciones al inicio.
-Se aumento el tamaño de la caja de colicion del ataque Glyph Dash Strike cuando Weiss realiza el salto en la version B.
-Se aumento la ditancia de empuje del ataque Glyph Dash Triple Strike en el ultimo golpe.
-Se agrego intro especial vs Ruby, Blake y Yang.

Actualizacion v 2.6
Actualizado el gameplay a la version 2.0 de los chars estilo "OHMSBY".
Se cambiaron los portraits 9000,0 y 9000,1.
Se agregaron explods y se agrego el fondo en el astral heat.
Se agrego un explod cuando usa el modo ultimate burst estilo persona 5.
Se cambio la animacion cuando activa el modo ultra burst.
Ahora los nombres de los ataques en el archivo .CMD son los correctos.
Se actualizo el archivo uno tag.
Se corrigio un error en la patada con el golpe 5AAA (statedef 202) en el que Weiss quedaba en el aire si cancelaba el ataque y el segundo golpe ya no derriba al oponente si lo golpea en el suelo.
Se aumento la distancia del ataque Glyph Dash Strike (a).
Se aumento la distancia del super  Snow Flurry y se redijo la distancia (x) en el ultimo golpe en el que empuja al oponente.
Ahora el ultimo golpe del ataque Glyph Dash Triple Strike empuja al oponente a una mayor distancia.
Se aumento el tiempo en el que aparece el helper en el ataque Ice Shard, los helpers van en la misma direccion en la que este el oponente en ese momento.
Se aumentaron el tamaño de los helpers del ataque Ice Pillar se cambio la distancia en la que aparece el helper de la version (b).
Ahora se puede cancelar Ice Pillar por Ice Shard.
Ahora los glyphs funcionan igual que en el juego original tanto para impocarlos como para realizar los ataques Twisting, Piercing y Piroutte (solo si esta cerca de un glyph).
Se agrego una nueva paleta.
Se corrigio un error en el que no se veia el escenario si se reiniciaba la pelea durante el astral heat.
Se redujo la ditancia (y) cuando golpea al oponente en el segundo golpe con el boton B.
Se aumentaron de tamaño las cajas de colision los ataques Twisting, Snow Globe y el golpe en el aire con el boton A (statedef 600). 
Se cambiaron los efectos del ataque Glacial Torrent. 

Weiss movelist 
------------------------
White Night
~D, D, a+b
Snow Flurry
~D, DB, B, a+b
Glacial Torrent
~D, DF, F, a+b
------------------
Snow Globe
~F, D, DF, b
Precision Parry
~D, D, c
Ice Pillar
~D, D, b
Ice Pillar
~D, D, a
Ice Shard (manten apretado el boton c para cambiar los Glyph)
~D, DF, F, c
Ice Shard (manten apretado el boton b para cambiar los Glyph)
~D, DF, F, b
Ice Shard (manten apretado el boton c para cambiar los Glyph)
~D, DF, F, a
Glyph Dash Triple Strike*
~D, DB, B, c
Glyph Dash Strike*
~D, DB, B, b
Glyph Dash Strike*
~D, DB, B, a
Snowstorm (Air)*
~D, DB, B, c 
Snowfall (Air)* 
~D, DB, B, b
Snowfall (Air)* 
~D, DB, B, a
Twisting (Air) (solo si esta cerca de un Glyph)
~U+a
Piercing (Air) (solo si esta cerca de un Glyph)
~U+b
Piroutte (Air) (solo si esta cerca de un Glyph)
~U+c
------------------
Ultra burst
~y+z
Burst (si recibes un ataque)
~y+z
Grab (se puede hacer en el aire y corriendo)
~z 
Roman Cancel (para realizar mas combos)
~x
Taunt (al terminar aumenta la barra de poder)
~s
Dodge (Air) (en el suelo se puede realizar hacia adelante o hacia atras)
~y

combo=* (cambian de ataque solo si esta cerca de un Glyph)

Agradecimientos a: 
OHMSBY (por dejarme usar sus chars como plantilla)
Ehm (sprites del juego BlazBlue: Cross Tag Battle)
DatKofGuy (sound rips)
Kim SeokJin (paletas nuevas)
holn (por crear la IA para Weiss)
DeathScythe (efeto de nieve usados para el astral heat de su stage Snow City)
Chris Parker (sprites para el explod estilo persona 5)
Mr. Giang (fondo para el astral heat de Blake)
ILoveMyself (portrait 9000,1)
CozySquirtle (portrait 9000,0)
y a ti por descargarlo
```

---

## English Translation

| Spanish | English |
|---------|---------|
| Este es mi segundo char del Juego Blazblue Cross Tag Battle y la segunda del team RWBY | This is my second character from BlazBlue Cross Tag Battle and the second from Team RWBY |
| Actualizacion | Update |
| se agregaron mas combos | added more combos |
| ataques normales especiales y supers | normal, special, and super attacks |
| se corrigieron algunos combos que se hacian en el suelo y agachado | fixed some combos that were done on the ground and crouching |
| cajas de colision | hitboxes |
| helpers | helpers |
| Ice pillar | Ice Pillar |
| clones de Weiss | Weiss clones |
| proyectiles | projectiles |
| golpe pesado en el aire | heavy air hit |
| lanza al oponente a mayor distancia | launches the opponent farther |
| cancelado en el momento justo | canceled at the right moment |
| tiempos y cajas de colision | timing and hitboxes |
| efectos que faltaban | missing effects |
| propiedades de algunos golpes | properties of some hits |
| crear mas variedad en los combos | create more combo variety |
| evitar algunos infinitos | avoid some infinites |
| se destruye con cualquier ataque | destroyed by any attack |
| circulos magicos | magic circles (glyphs) |
| explods | explods (MUGEN visual effects) |
| agarre normal | normal grab |
| tag system | tag system |
| IA | AI |
| voz en Japones | Japanese voice |
| nombres de los ataques | attack names |
| Glyph Dash Strike | Glyph Dash Strike |
| atras del oponente | behind the opponent |
| en el suelo | on the ground |
| sonidos de corte | slash sounds |
| glyphs | glyphs |
| Ice Shard | Ice Shard |
| pared | wall |
| escenarios | stages |
| version EX | EX version |
| atamaño | size (typo: tamaño) |
| puede mover el oponente | opponent can move |
| juego original | original game |
| patada | kick |
| boton | button |
| astral heat | Astral Heat |
| distancia entre el personaje | distance between characters |
| se detiene al correr | when stopping while running |
| Snowfall | Snowfall |
| caer al suelo | landing on the ground |
| caja de colicion | hitbox (typo: colisión) |
| salto | jump |
| ditancia de empuje | push distance (typo: distancia) |
| ultimo golpe | final hit |
| intro especial | special intro |
| portraits | portraits |
| fondo | background |
| ultimate burst | Ultimate Burst |
| modo ultra burst | Ultra Burst mode |
| uno tag | Uno Tag |
| quedaba en el aire | stayed in the air |
| derriba al oponente | knocks down the opponent |
| super | super (move) |
| redijo | reduced (typo: redujo) |
| empuja | pushes |
| impocarlos | impose them (place glyphs) |
| paleta | palette |
| reiniciaba la pelea | restarting the fight |
| movelist | movelist |
| manten apretado el boton | hold the button |
| cambiar los Glyph | change the Glyph |
| solo si esta cerca de un Glyph | only if near a Glyph |
| Burst (si recibes un ataque) | Burst (when hit) |
| se puede hacer en el aire y corriendo | can be done in the air and while running |
| Roman Cancel (para realizar mas combos) | Roman Cancel (for more combos) |
| Taunt (al terminar aumenta la barra de poder) | Taunt (increases power bar when finished) |
| Dodge (Air) (en el suelo se puede realizar hacia adelante o hacia atras) | Dodge (Air) (on ground can be done forward or backward) |
| cambian de ataque solo si esta cerca de un Glyph | attack changes only if near a Glyph |
| Agradecimientos a | Credits to |
| por dejarme usar sus chars como plantilla | for letting me use their chars as template |
| sprites del juego | game sprites |
| sound rips | sound rips |
| paletas nuevas | new palettes |
| por crear la IA para Weiss | for creating the AI for Weiss |
| efeto de nieve | snow effect (typo: efecto) |
| stage | stage |
| fondo para el astral heat | background for Astral Heat |
| y a ti por descargarlo | and to you for downloading |
