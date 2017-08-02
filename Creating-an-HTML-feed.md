You can set up inforss to generate a headline feed from an HTML page. When you do this, inforss will load the HTML page up at the specified frequency, and parse it with the regexes you supply to create headlines.

A note: Please read the documentation on javascript regexes - it's both important, and helpful.

When you go to an HTML feed in the options screen, you'll notice an 'HTML parser' button. Click this to pop up the (modal) dialogue that allows you to configure the feed.

Please note that the HTML parser has to fetch the whole page (including scripts) and some pages can take a while to load, so the source box may appear blank for a while.

This has the following boxes:

**URL**: This contains the url of the page you wish to scan for headlines. You an change this from here if you wish.

**Encoding detector**: Set to auto to use whatever is specified in the response headers supplied by the server, or manual to specify an encoding yourself. If you haven't set this to manual, inforss will scan the page for an equivalent http metadata tag and put that in the box. You may then set the encoding to manual and refetch the page. _Note_: This won't be necessary in the next release.

**Get Html**: Press to refetch the HTML data (if you've over edited it or want to select a manual encoding)

**Source / HTML / Result**: 

1. The 'Source' tab shows the source of the HTML page, which can be edited though given the size of the box, you'd do better to copy paste it into a text editor.
1. The HTML tab renders the page you are using as a feed.
1. The Result tab shows the results of applying the regexes and the headlines you'll get

Regular Expression 
Fill in your regex in the rather odd 3 line box that only allows text in the middle line.
[Test] - Runs your regular expression again the page, and switches to the Result tab to show the results
[Build] - Select a part of the page in the text box, and click build. This will attempt to produce a regular expression to produce headlines.

note: explain what the match expressions are.

Your regular expression is matched repeatedly through the HTML to generate all the headlines it can. 

The following boxes allow you to determine the components of the headline. You may use text and $1-$9 to specify matches from the regex or $# to indicate the headline number.

Headline

Body

Published date

Link

Category

Start After

Stop Before

Direction

A note about the encoding: If the encoding is specified in the page header, it will be correctly automatically detected and the value placed in the 'Encoding' box. If however, the encoding is specified as an HTML meta tag, then inforss will fill in the 'Encoding' box with the specified encoding, but you will need to set the encoding to manual and press the 'Get HTML' button to refresh the page with the new encoding. I know this is not ideal.
