You can set up inforss to generate a headline feed from an HTML page. When you do this, inforss will load the HTML page up at the specified frequency, and parse it with the regexes you supply to create headlines.

A note: Please read the documentation on javascript regexes - it's both important, and helpful.

When you go to an HTML feed in the options screen, you'll notice an 'HTML parser' button. Click this to pop up the (modal) dialogue that allows you to configure the feed.

This has the following boxes:

URL: This contains the url of the page you wish to scan for headlines. You an change this from here if you wish.

Encoding detector: Set to auto to use whatever is specified in the response headers supplied by the server, or manual to specify an encoding yourself. If you haven't set this to manual, inforss will scan the page for an equivalent http metadata tag and put that in the box. You may then set the encoding to manual and refetch the page.

Get Html

Source / HTML / Result

Regular Expression [Test]
                   [Build]

Headline

Body

Published date

Link

Category

Start After

Stop Before

Direction

A note about the encoding: If the encoding is specified in the page header, it will be correctly automatically detected and the value placed in the 'Encoding' box. If however, the encoding is specified as an HTML meta tag, then inforss will fill in the 'Encoding' box with the specified encoding, but you will need to set the encoding to manual and press the 'Get HTML' button to refresh the page with the new encoding. I know this is not ideal.
