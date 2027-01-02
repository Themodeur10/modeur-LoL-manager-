> [!WARNING]
> **No juegues a LoL en pantalla completa con la aplicación, no es nada recomendable.** Los overlays no se muestran en ese modo. En LoL, elige el modo de pantalla **Sin bordes**: el juego sigue ocupando toda la pantalla. En TFT, la pantalla completa funciona bien.

![Logo de MLM](captures/logo.png)

[English](README.md) · [Français](README.fr.md) · **Español** · [Deutsch](README.de.md) · [简体中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md)

# ModeurLolManager

Un compañero para League of Legends y Teamfight Tactics, en Windows. Reúne tus estadísticas, la preparación de tus partidas y varios overlays que se muestran encima del juego.

<!-- version -->
**[Descargar la versión 0.64.0 para Windows](ModeurLolManager-0.64.0-windows.zip?raw=true)**
<!-- /version -->

La aplicación está disponible en español, inglés, francés, alemán, chino simplificado, coreano y japonés. Elige el idioma con el globo de la parte superior de la ventana o en **Ajustes > Apariencia**.

[Ver las novedades de cada versión (en francés)](NOUVEAUTES.md)

![Inicio de la aplicación](captures/es/accueil.png)

## Qué hace la aplicación

- **Antes de la partida**: builds, runas y consejos para preparar tu selección en LoL, y las composiciones del momento para TFT.
- **Durante la partida**: varios overlays, para LoL y para TFT. Tú eliges qué muestran y los colocas donde quieras.
- **Después de la partida**: tu historial, un balance y tu progreso.

La aplicación también tiene una pizarra de coaching, una grabadora de partidas y temas de temporada.

## Las páginas de la aplicación

Una explicación por cada entrada del menú, a la izquierda de la ventana, y después el coaching.

| Página | Para qué sirve |
|---|---|
| **Inicio** | Tu resumen, para LoL o para TFT: tus rangos, tu forma reciente, tus campeones del momento y tus últimas partidas. |
| **Perfil** | Tu historial, tus estadísticas por campeón y tu maestría. Haz clic en una partida para ver los detalles. La búsqueda de arriba abre el perfil de otro jugador de tu servidor. |
| **Progreso** | El balance de cada partida, comparado con tus medias, y la evolución de tu juego: PL, winrates por campeón y por posición. También puedes fijarte objetivos. |
| **Campeones** | La ficha de cada campeón: tus estadísticas con él, sus runas y su build. Elige entre la Grieta, ARAM, ARAM: Mayhem y Arena. |
| **Mis pools** | Los campeones que te gusta jugar en una posición, 6 como mucho por pool. Durante la selección, la aplicación compara los del pool activo y te aconseja uno. |
| **Mis builds** | Tus propias páginas de runas y tus propios objetos para un campeón. Los importas en LoL con un clic. |
| **Matchups** | Tu duelo contra un campeón: un consejo, el winrate de ese duelo, las runas y los objetos que se juegan contra él. Puedes escribir tus notas y las encontrarás durante la selección y en partida. |
| **Counter pick** | Las mejores elecciones contra un campeón, los momentos en que es más fuerte y consejos para cada campeón de tu pool. Durante la selección, haz clic en un rival para abrir su ficha. |
| **Selección** | Se abre durante la selección de campeones. Muestra los picks y los bans, tu pool, el winrate de tu duelo, y el build y las runas que importar. |
| **En partida** | Se abre al principio de la partida. Muestra tu build recomendado, tus notas y una tarjeta por jugador con su rango, sus winrates y su KDA. |
| **TFT** | Las composiciones del momento, con sus objetos y sinergias, y la ficha de cada personaje. Puedes crear tus propias composiciones y añadir tus preferidas a favoritos. |
| **Vídeos** | La grabadora de pantalla, que se activa aquí para LoL, TFT o ambos. Graba tus partidas sola y guarda clips de tus asesinatos en LoL, o de los últimos 30 segundos con `F6`. Tú eliges la calidad, el sonido, la carpeta y el espacio máximo. |
| **Overlays** | Los paneles que se muestran encima del juego, con una vista distinta para cada modo. Eliges su contenido, su posición, su tamaño y sus atajos, y lo guardas todo como preset. |
| **Ajustes** | La apariencia y el idioma de la aplicación, las actualizaciones y tus presets de ajustes de LoL: teclas, mapa, interfaz, sonido y gráficos. Crea tantos como quieras y aplícalos con un clic, incluso en otra cuenta. |
| **Coaching** | Una pestaña de la página Overlays. Abre una pizarra en la pantalla para dibujar, escribir o colocar campeones en el mapa de la Grieta. `F11` la abre y la cierra. |

![Composiciones de TFT del momento](captures/es/tft.png)

![Overlay de TFT](captures/es/overlay-tft.png)

![Balance de una partida de LoL](captures/es/bilan.png)

Los jugadores que aparecen son ficticios.

## Instalación

1. Descarga el zip, haz clic derecho sobre él y elige «Extraer todo». Pon la carpeta en un lugar donde vaya a quedarse, por ejemplo en tus documentos.
2. En LoL, elige el modo de pantalla **Sin bordes**. En TFT, la pantalla completa sirve.
3. Abre el cliente de LoL y ejecuta `modeur-lol-manager.exe`.

Deja abierto el cliente de LoL, también para TFT: de ahí lee la aplicación tus estadísticas.

La aplicación no está firmada, así que Windows puede mostrar una pantalla azul. Haz clic en «Más información» y luego en «Ejecutar de todas formas».

Después, la aplicación se actualiza sola, salvo si lo desactivas en **Ajustes > Actualizaciones**. Tras cada actualización te muestra lo que ha cambiado.

## Atajos

| Tecla | Efecto |
|---|---|
| `F6` | Guarda los últimos 30 segundos en vídeo, si la grabadora está activada |
| `F7` | Oculta o muestra todo el overlay |
| `F9` | Muestra u oculta algunos paneles de LoL, o pliega el de TFT |
| `F10` | Mueve los paneles en la pantalla |
| `F11` | Abre o cierra la pizarra de coaching. `Esc` también la cierra |

Las teclas se cambian en **Overlays > General > Atajos**.

## Calendario de los temas de temporada

| Tema | Fechas |
|---|---|
| Año Nuevo | 31 de diciembre, 1 de enero |
| Año Nuevo Lunar | Según el año, ver más abajo |
| San Valentín | 10 al 15 de febrero |
| San Patricio | 17 de marzo |
| Pascua | Según el año, ver más abajo |
| Día de los inocentes francés (April Fools) | 1 de abril |
| Eid al-Adha | Según el año, ver más abajo |
| 14 de julio | 13 al 15 de julio |
| Verano | 16 de julio al 31 de agosto |
| Halloween | 15 de octubre al 2 de noviembre, salvo el 27 de octubre |
| Aniversario de LoL | 27 de octubre |
| Worlds | 3 al 15 de noviembre |
| Navidad | 1 de diciembre al 6 de enero, salvo durante el Año Nuevo |

Los temas vuelven cada año, sin actualización. Estos tres cambian de fechas:

| Año | Año Nuevo Lunar | Pascua | Eid al-Adha |
|---|---|---|---|
| 2027 | 5 al 9 de febrero | 20 al 29 de marzo | 15 al 19 de mayo |
| 2028 | 25 al 31 de enero | 8 al 17 de abril | 4 al 8 de mayo |
| 2029 | 12 de febrero, 13 de febrero, 16 al 18 de febrero | 24 al 31 de marzo, 2 de abril | 23 al 27 de abril |
| 2030 | 2 al 8 de febrero | 17 al 22 de abril | 12 al 16 de abril |
| 2031 | 22 al 28 de enero | 6 al 14 de abril | 2 al 5 de abril |
| 2032 | 10 de febrero, 11 de febrero, 16 de febrero | 20 de marzo, 26 al 29 de marzo | 21 al 25 de marzo |
| 2033 | 30 de enero al 5 de febrero | 9 al 18 de abril | 10 al 14 de marzo |
| 2034 | 18 al 24 de febrero | 2 al 10 de abril | 28 de febrero al 4 de marzo |
| 2035 | 7 al 9 de febrero | 18 al 26 de marzo | 17 al 21 de febrero |
| 2036 | 27 de enero al 2 de febrero | 5 al 14 de abril | 6 al 10 de febrero |
| 2037 | 15 al 20 de febrero | 28 al 31 de marzo, 2 al 6 de abril | 25 al 29 de enero |

Cuando el Año Nuevo Lunar cae durante San Valentín, conserva su víspera y su primer día, y San Valentín conserva el 14 de febrero. El 1 de abril siempre es para el April Fools, incluso durante la Pascua.

El Eid al-Adha se muestra desde la víspera hasta tres días después, según el calendario oficial saudí. La fiesta puede moverse un día según el país y la observación de la luna: el tema cubre esa diferencia. Si cae durante la Pascua, tiene prioridad.

## Conviene saber

La aplicación no inyecta nada en el juego, no lee su memoria y no juega por ti.

Tus estadísticas vienen del cliente de LoL y de la API del juego, en tu PC. Las estadísticas generales vienen de [OP.GG](https://op.gg), solo si las activas, y tu nombre nunca se le envía.

---

ModeurLolManager isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
