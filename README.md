# Starbound xBRZ 4X

**Enhance Starbound's pixel art with smoother edges and cleaner textures, without changing the original sprite dimensions!**

## About the Project

Starbound xBRZ 4X is a texture enhancement tool developed to improve the visual quality of Starbound by applying the xBRZ 4X upscaling algorithm to the game's original textures and those provided by installed mods.

The idea behind this project came from my own experience playing Starbound. I wanted to improve the appearance of the game's textures, particularly their jagged edges and rough outlines, while preserving the original pixel art aesthetic.

Instead of simply enlarging the textures and making everything appear bigger on screen, I developed a solution that allows Starbound to use textures with four times their original resolution while maintaining their original in-game dimensions.

The tool automatically scans the game's assets and installed mods, processes the selected textures, and generates a separate package that can be loaded by Starbound.

## Visual Comparison

See the difference between the original Starbound textures and the enhanced versions generated with xBRZ 4X.

<p align="center">
  <img src="images/comparison.png" width="100%" alt="Starbound original vs xBRZ 4X">
</p>

## How Does It Work?

The project consists of two main components:

### 1. Starbound-xBRZ.exe

The main Windows application is responsible for automating the entire texture enhancement process.

Its main responsibilities include:

- Automatically locating the Starbound installation.
- Scanning the game's original assets and installed mods.
- Identifying texture conflicts and respecting the game's asset loading priority.
- Selecting which texture categories should be processed.
- Applying the xBRZ 4X algorithm to the selected textures.
- Generating the final `xbrz4x.pak` package.
- Managing the installation and removal of the enhancement.

### 2. OpenGL DLL (opengl32.dll)

This component is responsible for making the upscaled textures work correctly inside the game.

Since Starbound normally associates texture dimensions with their in-game rendering dimensions, simply replacing the original textures with 4X versions would make sprites appear four times larger.

To overcome this limitation, I implemented a texture replacement approach that allows the game to use the higher-resolution versions while preserving the original visual dimensions.

The DLL intercepts the texture loading process and redirects it to the corresponding upscaled textures.

**The original game files and installed mod assets are never directly modified.**

## Main Features

- **4X Texture Upscaling:** Applies the xBRZ algorithm to improve texture edges and preserve the original pixel art style.
- **Mod Support:** Processes textures from the base game and installed mods.
- **Texture Conflict Resolution:** Respects Starbound's asset loading priority when multiple sources provide the same asset.
- **Selective Processing:** Allows users to choose which texture categories they want to enhance.
- **Automatic Package Generation:** Creates a separate `xbrz4x.pak` package.
- **Runtime Texture Replacement:** Uses an OpenGL DLL to load enhanced textures without changing their original in-game dimensions.
- **Easy Installation and Removal:** The application manages the enhancement without requiring users to manually modify original game files.

## Performance & Testing

The project was developed and tested with Starbound 1.4.4 (64-bit).

The following results were obtained during development:

| Metric | Environment Only | All Categories |
|---|---:|---:|
| Processed textures | 8,564 | 21,879 |
| Package size | 213 MB | 498 MB |
| Processing time | 17 seconds | 20 seconds |

During PC gameplay tests, the game maintained approximately 60 FPS, with GPU memory usage reaching approximately 2.8 GB when all texture categories were enabled.

The project was also successfully tested on actual Steam Deck hardware using Proton Experimental.

## Installation

### Windows

1. Download and extract the application.
2. Run `Starbound-xBRZ.exe`.
3. Allow the application to locate your Starbound installation and scan your installed mods.
4. Select the texture categories you want to process.
5. Generate the `xbrz4x.pak` package.
6. Use the application's installation option to enable the enhancement.
7. Launch Starbound and enjoy!

### Steam Deck

The application has been successfully tested on Steam Deck using Proton Experimental.

1. Add `Starbound-xBRZ.exe` to Steam as a non-Steam game.
2. Open Starbound's Properties and select **Proton Experimental** under Compatibility.
3. In Starbound's launch options, add the following command:

   `WINEDLLOVERRIDES="opengl32=n,b" %command%`

4. Launch `Starbound-xBRZ.exe` through Steam.
5. Select the texture categories you want to process.
6. Generate the `xbrz4x.pak` package.
7. Launch Starbound and enjoy the enhanced textures!

## Important Notes

- The application currently supports Windows 64-bit.
- Steam Deck compatibility has been tested using Proton Experimental.
- The custom `opengl32.dll` is incompatible with other DLLs using the same name, including the one used by ReShade.
- Whenever mods that modify textures are installed, removed, or updated, the texture package should be regenerated.
- Multiplayer compatibility has not been extensively tested.
- Very large mod collections have not been extensively tested.

For the best visual results, I recommend using 3x or 4x zoom.

## Development Process & Credits

This project was developed through a combination of my own research, technical implementation, testing, and AI-assisted development.

The **xBRZ algorithm integration and testing were carried out by me**. I worked on implementing the algorithm into Starbound's texture pipeline and developing the method that allows the game to load upscaled textures while preserving their original in-game dimensions.

I also developed the approach used to replace the original textures with their 4X versions during gameplay, without directly modifying the original game assets or installed mods.

For the development of the Windows executable, I collaborated with **Claude (Anthropic)**, which assisted me in building the application and its automation system.

Claude helped with the implementation of the tool responsible for scanning game assets and installed mods, resolving texture conflicts, automating batch processing through xBRZ, and generating the final `xbrz4x.pak` package.

The technical decisions, algorithm integration approach, implementation, and validation were part of my own work, while Claude served as an AI development assistant throughout the creation of the executable and automation tools.

This project started as a personal attempt to improve Starbound's visuals and eventually became a much larger technical challenge involving image processing, asset management, texture loading, and OpenGL integration.

## Final Words

I created this project because I love Starbound and wanted to give its beautiful pixel art a little extra polish.

I hope this tool helps other players enjoy the game in a new way, especially those who, like me, spend countless hours exploring the universe and experimenting with mods.

Enjoy!
