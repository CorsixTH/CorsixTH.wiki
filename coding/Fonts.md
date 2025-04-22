CorsixTH uses the original Theme Hospital font to display characters from the original European languages. For languages that use characters not in this limited set, the Freetype library can be used to load an external font with a fuller range.

The requirement for full language support is a pan-CJK font in one file. The only freely available and suitable font is [Google/Adobe Noto](https://fonts.google.com/noto), which is in [many distributions](https://repology.org/project/fonts%3Anoto-cjk/versions). 
This has also been put into one file by [satbyy](https://github.com/satbyy/go-noto-universal/releases), [klokantech](https://github.com/klokantech/klokantech-gl-fonts), or the larger and [official variable OTC](https://github.com/notofonts/noto-cjk/tree/main/Sans#variable-otcs). Other fonts will display square boxes, so-called 'tofu', in place of Chinese, Japanese and Korean characters.

#### Configure for more characters

To use the support for additional fonts there are two steps you need to take:

1. Download a suitable font file, such as Noto linked above.

2. Specify the location of your desired font file in the configuration file in the variable ` unicode_font `. You can also do this through the Font option in the game at the Options menu. For information how to find your configuration file check [[here|Configuration File]].

#### Font bundling

Windows and Linux release packages should include the Noto font. macOS includes the suitable font Arial, which is selected by CMake if another path isn't chosen, but Noto may be used here too.  
The first option for packaging a font is to depend on a font installed by a package manager and use the path in the build configuration, For Ubuntu this would be `cmake <other settings> -DWITH_FREETYPE2=ON -DWITH_FONT=/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc`  
The second option is to put the font file in the CorsixTH folder alongside CorsixTH.lua. It must have an extension that is one of ttc, ttf, otc, otf. This will be used if the user setting was not set or does not exist.
