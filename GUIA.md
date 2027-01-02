# Cómo instalar Launcher DIY y SS Link

Guía paso a paso, desde cero, para Windows 10 u 11 de 64 bits. En el móvil no funciona: ábrela en tu PC.

📄 [Descargar la guía en PDF](https://github.com/DisasterM4S/launcher-diy/raw/main/docs/guia/Guia-Launcher-DIY-y-SS-Link.pdf)

- **Launcher DIY** (pasos 1 y 2): tus juegos en una biblioteca y el randomizador de Pokémon. Con esto ya puedes jugar por tu cuenta.
- **[SS Link](https://github.com/SamuelFriasNieto/ss-link)** (pasos 3 a 5): otro programa gratuito, de Samuel Frías. Solo lo necesitas para jugar con amigos por internet.

**Los juegos los pones tú**: ninguno de los dos programas los incluye. Los de Nintendo 3DS tienen que estar descifrados.

**Ir a:** [1. Instala Launcher DIY](#1-instala-launcher-diy) · [2. Añade un juego](#2-añade-un-juego-y-juega) · [3. Instala SS Link](#3-instala-ss-link) · [4. El mismo randomizado](#4-preparad-el-mismo-randomizado) · [5. La sala](#5-entrad-en-la-misma-sala) · [¿Algo no funciona?](#algo-no-funciona)

## 1. Instala Launcher DIY

1. Entra en la [página de Launcher DIY](https://github.com/DisasterM4S/launcher-diy#readme) y pulsa **Descargar para Windows**. Son unos 190 MB.
2. Haz clic derecho en el zip y elige **Extraer todo**. Ponlo en una carpeta normal, por ejemplo `C:\Juegos`.
3. Abre la carpeta extraída y haz doble clic en **`Launcher DIY.exe`**.
4. Si sale «Windows protegió su PC», pulsa **Más información** y después **Ejecutar de todas formas**. Sale porque el programa no está firmado: el certificado es de pago.

> [!IMPORTANT]
> Los fallos más comunes:
> - Abrirlo desde dentro del zip, sin extraerlo.
> - Ponerlo en Archivos de programa.
> - Bajar «Source code» o un archivo «Cambios». El bueno empieza por `Launcher.DIY`.

Las próximas versiones se instalan con el botón **Actualizar** del propio programa. Tus juegos y partidas se conservan.

## 2. Añade un juego y juega

1. **Arrastra tu juego** a la ventana, o pulsa **Añadir juegos**. Va solo a su consola.
2. Selecciónalo y pulsa **Jugar**. El emulador de Nintendo 3DS ya viene incluido.
3. ¿Otra consola? Elígela en la lista y pulsa **Configurar emulador**.

![Biblioteca de Nintendo 3DS, con los botones Añadir juegos, Jugar y Configurar emulador](docs/guia/biblioteca.jpg)

Si dice que falta Visual C++ o `MSVCP140.dll`, instala [Visual C++ de Microsoft](https://aka.ms/vc14/vc_redist.x64.exe), que es gratis, y vuelve a abrir el juego.

## 3. Instala SS Link

Lo tenéis que instalar todos los que vayáis a jugar juntos.

1. Entra en la [última versión de SS Link](https://github.com/SamuelFriasNieto/ss-link/releases/latest).
2. En «Assets», descarga **`ss-link-Setup.exe`** y ábrelo.
3. Si Windows avisa, pulsa **Más información** y **Ejecutar de todas formas**.
4. Se instala y se abre solo. Cuando lo veas, **ciérralo**: el juego lo abrirás desde Launcher DIY.

Para Pokémon X e Y, SS Link pide:

- El juego completo en `.3ds` o `.cci`, descifrado.
- Una gráfica con Vulkan 1.1 y los controladores al día.
- Cerca de 1,5 GB de memoria libre.

> [!WARNING]
> ¿No sale «Ejecutar de todas formas»? Es el «Control inteligente de aplicaciones» de Windows. Lee su aviso antes de quitarlo: en algunas versiones no se puede volver a activar sin reinstalar Windows.

## 4. Preparad el mismo randomizado

Solo con Pokémon Y. Instala antes SS Link.

1. **Uno de vosotros** elige Pokémon Y en Launcher DIY y pulsa **Randomizar**.
2. Marca las opciones que queráis y, en «Comodidades», **Compatible con SS Link**.

   ![La opción Compatible con SS Link, activada](docs/guia/compatible.jpg)
3. Pulsa el botón de compartir, arriba a la derecha, copia **tu código** y pásaselo a los demás. Después pulsa **Randomizar**.

   ![Semilla y código, con el botón de compartir a la derecha](docs/guia/codigo.jpg)
4. **Los demás** entran en el mismo sitio, pegan el código en **Usar el código de un amigo**, pulsan **Usar** y luego **Randomizar**.

Para que salga igual, todos debéis partir del mismo Pokémon Y original.

**¿Sin randomizar?** Con tu Pokémon X o Y en `.3ds`: **Más opciones > Archivo > Jugar con SS Link**.

## 5. Entrad en la misma sala

Caben hasta 8 jugadores.

1. En Launcher DIY, elige el juego y pulsa **Jugar**. Se abre en SS Link.
2. **Uno** pulsa **Crear sala**, pone su nombre y pasa el código.
3. **Los demás** pulsan **Tengo un código**, lo escriben y pulsan **Unirse**.
4. Para compartir medallas y combates, pulsa el nombre de tu amigo y elige **Historia en pareja**.

![Dos jugadores en Ciudad Novarte, con la sala a la derecha](docs/guia/sala.jpg)

**Antes de cerrar, guarda dentro del juego**, desde su menú. En SS Link empiezas una partida nueva, aparte de la de Azahar. Deja apagado su límite de nivel si usas el de Launcher DIY.

| Botón | Teclado |
| --- | --- |
| A | X |
| B | Z |
| Start | Intro |
| Moverse | Flechas |

También puedes jugar con mando.

## ¿Algo no funciona?

| Qué pasa | Qué hacer |
| --- | --- |
| El juego no abre o dice que está cifrado | Hace falta una copia descifrada de tu propio cartucho. |
| «SS Link ya está abierto» | Ciérralo y pulsa Jugar otra vez en Launcher DIY. |
| Jugar no abre SS Link | Selecciona el juego: Más opciones > Archivo > Jugar con SS Link. |
| SS Link no acepta el juego | Tiene que ser `.3ds` o `.cci`. Si es un randomizado, créalo de nuevo con «Compatible con SS Link». |
| No veo a mi amigo en el mapa | Tenéis que estar en la misma sala, en el mismo lugar del juego y fuera de la pantalla de título. |
| Va lento | En SS Link, baja la velocidad, y la resolución en Ajustes > Vídeo. |

**¿Sigues sin poder?**

- **Launcher DIY:** ve a Ajustes > «¿Algo no funciona?» > **Revisar**, copia el informe y mándamelo por [Instagram](https://www.instagram.com/launcherdiy/) o [cuéntamelo aquí](https://github.com/DisasterM4S/launcher-diy/issues/new/choose).
- **SS Link:** pregunta en [su Discord](https://ss-link-app.vercel.app/discord).

Son proyectos de fans, sin relación con Nintendo, Game Freak ni The Pokémon Company. SS Link envía a su autor estadísticas anónimas de uso.
