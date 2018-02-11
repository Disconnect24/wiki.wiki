*Some information below is sourced from the [WiiBrew WC24 article](http://wiibrew.org/wiki/WiiConnect24).*
Information

 - `X-Wii-Mail-Check-Span` and `X-Wii-Download-Span` are available headers in `check.cgi`. Despite `Download-Span`'s naming, it does not handle anything with the 
[[Download]] scheduler. These headers are both synonymous and it's uncertain on why they both exist. They however appear to both need to be set, despite just setting the 
same thing.
