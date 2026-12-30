# Código del randomizador de Launcher DIY

Es el código de la parte de Launcher DIY que usa [Universal Pokémon Randomizer ZX 4.6.1](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/tree/v4.6.1), en la versión 0.3.116.

- `DiyPokemon*.java`: el adaptador.
- `Boundless/`: clases de ZX modificadas en 2026 para Pokémon Boundless Black 2. `gen5_offsets.ini` también está modificado.
- `Platino/`, `Negro2/`, `*.s` y `*.c`: los parches que el adaptador pone en los juegos. No incluye juegos.

Se compila con un JDK 8 y el `PokeRandoZX.jar` oficial:

```
javac -encoding UTF-8 -cp PokeRandoZX.jar -d adaptador DiyPokemon*.java
javac -encoding UTF-8 -cp PokeRandoZX.jar -d Boundless-clases Boundless/cuecompressors/*.java Boundless/com/dabomstew/pkrandom/*/*.java
```

Licencia: GPL-3.0 o posterior ([texto](LICENSE.txt)). Sin garantía.
