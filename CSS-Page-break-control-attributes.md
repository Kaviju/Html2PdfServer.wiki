CSS define some attributes to control page break when printing but most browser does not use them. This page lists the supported attributes in this application.

## Forced page breaks

CSS define two way to force page break:

- page-break-before: always;
- page-break-after: always;

Both are supported on these block elements: `"h1", "h2", "h3", "h4", "h5", "br", "p", "table", "tr"`

## Disallow page break

CSS define the attribute `page-break-inside: avoid; ` to prevent page break inside a block. This attribute is supported on all block elements.