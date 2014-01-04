# How to use TrueType fonts in CorsixTH

# Fonts

CorsixTH uses the fonts provided with Theme Hospital by default. This means that only the languages present in the original game will work correctly at first glance. However, CorsixTH also supports TrueType fonts through FreeType2.

# Configure for more characters

To use the support for additional fonts there are two steps you need to take:

1. Download a suitable font file, such as uming.ttc bundled in the following [package](http://archive.ubuntu.com/ubuntu/pool/main/t/ttf-arphic-uming/ttf-arphic-uming_0.2.20080216.1.orig.tar.gz) from [freedesktop.org](http://freedesktop.org/wiki/Software/CJKUnifonts/Download) or choose one on your system.

2. Specify the location of your desired font file in the configuration file in the variable {{{unicode_font}}}. You can also do this through the Font option in the game at the Options menu. For information how to find your configuration file check [[Configuration File|here]].