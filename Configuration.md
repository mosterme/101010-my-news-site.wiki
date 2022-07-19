# configuration.xml
```xml
<!--
  max   : number of items displayed for each feed.  (can be set globally and/or per feed)
  icon  : emoji or unicode character. used as favicon and logo. (e.g. 🌍 📰 👓 🛸 🛰️ 🚀)
  color : css file from ./assets/color/  (blue.css, green.css, flat.css or solarized.css)
  theme : css file from ./assets/theme/ (101010.css, planet.css, reader.css or slash.css)
-->
<config max="10" icon="📰" color="blue.css" theme="101010.css">
  <feed max="1">https://xkcd.com/rss.xml</feed>
  <feed>https://www.taz.de/rss.xml</feed>
  <feed>https://blog.fefe.de/rss.xml?html</feed>
  <feed>https://www.heise.de/newsticker/heise-atom.xml</feed>
  <feed>https://www.heise.de/security/rss/news-atom.xml</feed>
  <feed>https://www.sneakerfiles.com/feed/</feed>
  <feed>https://www.spiegel.de/index.rss</feed>
  <feed>https://www.tagesschau.de/xml/rss2/</feed>
  <feed>https://www.zdf.de/rss/zdf/nachrichten</feed>
</config>

```

# subscriptions.opml
```xml
<opml version="1.0">
  <head>
    <title>101010 - my news site</title>
    <!-- custom "classic" config tag for icon and themes -->
    <config icon="👨🏻‍💻" color="green.css" theme="reader.css"/>
  </head>
  <body>
    <outline title="Web Comics" text="Web Comics">
      <outline type="rss" title="xkcd.com" text="A webcomic of romance and math humor" xmlUrl="https://xkcd.com/rss.xml" max="1" />
    </outline>
    <outline title="Newspapers" text="Newspapers">
      <outline type="rss" title="FAZ.NET" text="Aktuelle Nachrichten online" xmlUrl="https://www.faz.net/rss/aktuell/" />
      <outline type="rss" title="Frankfurter Rundschau" text="Frankfurter Rundschau" xmlUrl="https://www.fr.de/rssfeed.rdf" />
      <outline type="rss" title="die tageszeitung" text="Kritischer, unabhängiger Journalismus" xmlUrl="https://www.taz.de/rss.xml" />
    </outline>
    <outline title="People" text="People">
      <outline type="rss" title="Fefes Blog" text="Verschwörungen aus aller Welt." xmlUrl="https://blog.fefe.de/rss.xml?html" />
      <outline type="rss" title="Grumpy Gamer" text="Ramblings about the Game Industry." xmlUrl="https://grumpygamer.com/rss/" />
      <outline type="rss" title="jwz" text="yes that jwz" xmlUrl="https://cdn.jwz.org/blog/feed/" />
    </outline>
    <outline title="Tech Blogs" text="tech blogs">
      <outline type="rss" title="CHIP" text="Artikel der CHIP-Redaktion" xmlUrl="https://www.chip.de/rss/rss_ssh_news.xml" />
      <outline type="rss" title="Golem.de" text="IT-News für Profis" xmlUrl="https://rss.golem.de/rss.php?feed=RSS2.0" />
      <outline type="rss" title="heise online" text="heise online" xmlUrl="https://www.heise.de/rss/heise-top-atom.xml" />
      <outline type="rss" title="heise Security" text="heise Security" xmlUrl="https://www.heise.de/security/rss/news.rdf" />
      <outline type="rss" title="Linux.com" text="News For Open Source Professionals" xmlUrl="https://www.linux.com/feed/" />
      <outline type="rss" title="Kotaku" text="Gaming Reviews, News, Tips and More." xmlUrl="https://kotaku.com/rss" />
    </outline>
    <outline title="TV News" text="TV News">
      <outline type="rss" title="CNN - World News" text="Breaking News and Video" xmlUrl="http://rss.cnn.com/rss/edition_world.rss" />
      <outline type="rss" title="ARD Tagesschau" text="Aktuelle Nachrichten" xmlUrl="https://www.tagesschau.de/xml/rss2/" />
      <outline type="rss" title="ZDF heute" text="Nachrichten aus aller Welt" xmlUrl="https://www.zdf.de/rss/zdf/nachrichten" />      
    </outline>
  </body>
</opml>

```