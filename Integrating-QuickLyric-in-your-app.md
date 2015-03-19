# Integrating QuickLyric in your app

Simply create an intent:

**Action:** com.geecko.QuickLyric.getLyrics

**Extras:** 
* key: "TAGS" 
* value: new String[]{artist, trackname}

And send it.

Basically, all you have to do is use this:

    startActivity(new Intent("com.geecko.QuickLyric.getLyrics").putExtra("TAG", new String[]{"Daft Punk", "Get Lucky"}));
