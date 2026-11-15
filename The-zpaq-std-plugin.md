# The zpaq-std plugin

Not there yet. It comes as the family's other plugins did
([PJA's](https://github.com/YadeWira/PJA/wiki/The-zpaq-std-plugin)): PRA's
codecs for [zpaq-std](https://github.com/YadeWira/zpaq-std)'s `-sa`, each
block carrying a ZPAQL decoder (an integer model, no floating point;
written with PJA's `tools/zpaql/zpaqlc.py`, opt=3, PCOMP of at most 64 KB),
so that any zpaq extracts it without the plugin.

Whether PRA's pixel model fits a ZPAQL decoder at a usable speed, or the
plugin needs a smaller model of its own, is the first thing to measure.
Its streams will be fixed when it ships (codec name, index, stream and
decoder, byte for byte).
