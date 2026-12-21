# Configuration

`Laminas\Escaper\Escaper` has only one configuration option available, and that is
the encoding to be used by the `Escaper` instance.

The default encoding is **utf-8**. Other supported encodings are:

- iso-8859-1
- iso-8859-5
- iso-8859-15
- cp866, ibm866, 866
- cp1251, windows-1251
- cp1252, windows-1252
- koi8-r, koi8-ru
- big5, big5-hkscs, 950, gb2312, 936
- shift\_jis, sjis, sjis-win, cp932
- eucjp, eucjp-win
- macroman

If an unsupported encoding is passed to `Laminas\Escaper\Escaper`, a
`Laminas\Escaper\Exception\InvalidArgumentException` will be thrown.

`escapeHtmlAttr()`, `escapeJs()` and `escapeCss()` convert the string to UTF-8 with
the mbstring extension. mbstring cannot convert **big5-hkscs** and **macroman**
(see [the encodings mbstring supports](https://www.php.net/manual/en/mbstring.supported-encodings.php)), so
for these two encodings those methods throw a
`Laminas\Escaper\Exception\RuntimeException`; `escapeHtml()` and `escapeUrl()`
work as usual.
