## configuration.xml
```xml
<config max="10" icon="📰" color="blue.css" style="101010.css">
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
### max
Defines how many items should be displayed for each feed. Can be set globally and / or per `<feed>`

### icon
Defines a Emoji or Unicode char as the favicon for the site. May also be used as logo in the site. (default:'📰')

### color
CSS stylesheet with color definitions. Possible values are `blue.css`, `flat.css`, `green.css` or `solarized.css`

### style
CSS stylesheet with layout definitions. Possible values are `101010.css`, `planet.css` or `reader.css`

### feed
The list of `<feed>*URL*</feed>` entries, that will be displayed on the site. See also [[Which sites are supported?]]