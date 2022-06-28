# XSLT Processor

This project requires a modern [XSLT Processor](https://en.wikipedia.org/wiki/XSLT#Processor_implementations).

## Debian
Debian has Saxon version 9 in their stable branch.

```$ sudo apt install libsaxonhe-java```

Create a wrapper script for convenience.

```$ echo java -jar /usr/share/java/Saxon-HE.jar \"\$\@\" > ~/bin/saxon```

## Saxonica
[Download](https://www.saxonica.com/download/java.xml) Saxon-HE Java directly from [Saxonica](https://www.saxonica.com/).

## Alternatives overview

Transformer   |  | Result
--------------|--|-------
xsltproc      |❌| warning: failed to load external entity "https://xkcd.com/rss.xml" [^1]
SaxonJS 2 CLI |❌| Transformation failure: Error FODC0002 at 101010.xsl<br> Cannot read file https://xkcd.com/rss.xml - Synchronous access to non-file resources is not allowed
Saxon-HE Net |❌| Error FODC0002 while evaluating xsl:message at line 12 of file 101010.xsl: Exception thrown by URIResolver resolving `https://xkcd.com/rss.xml` against `config.xml'
Saxon-HE Java |✔️| works as intended.

[^1]: Apparently `libxml2` and `xsltproc` do not support https.
* [Bug 400425 - xmllint does not support https dtd](https://bugzilla.gnome.org/show_bug.cgi?id=791491) 
* [Bug 791491 - xsltproc fails for external entities on https](https://bugzilla.gnome.org/show_bug.cgi?id=400425)
