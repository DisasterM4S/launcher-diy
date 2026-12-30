# Código de Launcher DIY

Es el código con el que se hizo la versión publicada más reciente. El de otra versión, desde la 0.3.117, está en su etiqueta: por ejemplo, `v0.3.117`.

Licencia: GPL-3.0 o posterior ([texto](../LICENSE)). Sin garantía. Los [créditos](../CREDITOS.md) dicen qué es de otros. Los sprites, sonidos y nombres de Pokémon son de sus dueños y esta licencia no los cubre.

| Carpeta | Contenido |
| --- | --- |
| `src/LauncherDIY.App` | La ventana y las páginas (C# y WPF). |
| `src/LauncherDIY.Core` | Biblioteca, emuladores, partidas y actualizaciones. Lee las partidas con PKHeX.Core. |
| `src/LauncherDIY.App/RandomizadorPokemon` | El adaptador de Universal Pokémon Randomizer ZX 4.6.1. `Boundless` son clases de ZX modificadas en 2026. |
| `docs` | La guía que va en la descarga y las licencias. |

## Compilar

Para probarla basta con Windows y el SDK de .NET 10, sin el randomizador:

```powershell
dotnet build src/LauncherDIY.App -c Release
```

Para la carpeta completa hacen falta además [PokeRandoZX.jar 4.6.1](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/releases/tag/v4.6.1) y un JDK 8 de 64 bits que incluya el runtime:

```powershell
.\Publicar.ps1 -PokemonZxJar 'C:\Herramientas\PokeRandoZX.jar' -JavaJdk 'C:\Herramientas\jdk8'
```

`Empaquetar.ps1` monta el zip con esa carpeta y los emuladores de un zip anterior. No se incluyen juegos.
