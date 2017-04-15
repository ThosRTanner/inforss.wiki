# General


Q: What is InfoRSS ?
A: infoRSS is a lightweight RSS reader. The difference with the other RSS reader is that this extension take a minimum of space in the browser, and the news are always displayed in the status bar (or in a toolbar at the top or bottom of the screen).

Q: What does InfoRSS look like ?
A: infoRSS installs a small icon (looks like an earth) in the status bar. The headlines are displayed beside this icon.

Q: How often a RSS feed is refresh ?
A: By default, every 30 minutes, but this can be customized by the user. Select the feed in the infoRSS menu, right click on it (ctrl click on Mac), and then change the refresh delay for the feed, and click on Apply. You can also open the main option dialog to change the settings.

Q: How many RSS feeds are displayed ?
A: By default, the top 3 news are displayed, but this can be customized by the user. Select the feed in the infoRSS menu, right click on it (ctrl click on Mac), and then change the number of titles to display for the feed, and click on Apply. There is also a "default value" for newly created feed. Each time you add a new feed in infoRSS, it will be created with the default value

Q: How many character per title are displayed ?
A: By default, the first 25 characters are displayed, but this can be customized by the user. Select the feed in the infoRSS menu, right click on it (ctrl click on Mac), and then change the number of charcater to display for the feed, and click on Apply.

Q: How can I know that a new version is available ?
A: Subscribe at the RSS feed of InfoRSS (available at http://inforss.mozdev.org/inforss.xml), and add it to infoRSS. You will always see the new version... Otherwise you can consult this site (http://inforss.mozdev.org) or simply open the extension manager, select infoRSS and try to update it. The extension manager will never see the beta version.

Q: Is InfoRSS available in foreign language ?
A: So far, InfoRSS is available in English (en-US), Swedish (sv-SE), German (de-DE), French (fr-FR), Italian (it-IT), Albanian (sq-AL), Brazilian/portuguese (pt-BR), Dutch (nl-NL), Spanish (es-ES), Japanese (ja-JP), Bulgarian (bg-BG), Danish (da-DK), Traditional Chinese (zh-TW), Simplified Chinese (zh-CN), Czech Republic (cs-CZ), Polish (pl-PL), Russian (ru-RU), Slovenian (sl-SL), finnish (fi-FI), Hungarian (hg-HG). If you want to have it in your language, just send me the translation of the file available on the main page of this site and I will included them in the next release. Please use the bug form to send them, and to keep track : http://inforss.mozdev.org/bugs.html)

Q: If I open several windows in Firefox, are they synchronized ?
A: Yes, when you open a new window in the browser, the known headlines from the main window are transfered in the new window. That is to say that viewed or banned headlines in the main window are considered as "viewed" or "banned" in the new window. When you click on an headline in one window, all window are synchronized and the headline bar is refreshed. When an headline is banned in one window, all open window are synchronized.

Q: Is this extension compatible with other Gecko product ?
A: Yes, It has been tested with Firefox, Mozilla, Seamonkey, Thunderbird, Flock.

Q: What are the html feed ?
A: A list of news from an HTML page (unlike rss or atom), extracted with an Regular Expression. Info on Regular Expression can be found here

Q: What is the cycling feature ?
A: If you set this feature to on, when an feed or a group of feed is selected, after X minutes (editable) the next feed or group is selected and become the current feed or group.

Q: Does infoRSS remember the read news after I close it ?
A: Yes, now in version 0.8.5, the extension use a local history file to store the read date, the viewed flaf, and the banned flag for each headline. This feature is improved in version 0.8.6. The locale history file is inforss.rdf

Q: Can I hear a podcast while I'm browsing ?
A: Yes, simply click on the speaker icon and a new tab will open with the podcast URL.

Q: What is the difference between a basic group and a playlist ?
A: All feeds that belong to a group are all fetched at the same time if cycling is not active, or one by one during a period of time that corresponf to the cycling setting. A playlist group fetchs its feeds according to the setting of the user: order and elapse for each feed.

Q: Is there a live demo available ?
A: You can see a live demo here.

Q: Is there any spyware or adware in the extension ?
A: This extension is absolutly free of adware or any other malware.



# Usage


Q: How do I add a new RSS feed in infoRSS ?
A: Just select the text of the feed's URL (in the url bar, in the browser, in a separae editor, ...), then drag and drop it onto the inforss icon in the status bar. In case of success, a popup window will display the main information of the feed: title, url, description, ...

Q: How do I remove a RSS feed in infoRSS ?
A: Just click on the inforss icon in the status bar, a popup menu will show the list of all RSS feeds infoRSS handles. Then click on the feed you want to remove, and drag and drop it on the trash icon in the menu.

Q: How do I select another RSS feed in infoRSS ?
A: Just click on the inforss icon in the status bar, a popup menu will show the list of all RSS feeds infoRSS handles. Then click on the feed you want to see in the status bar.

Q: How can I disable it ?
A: Just select the extension in the list of installed extension (menu > tool > extension) and click on "option". Then, on the first page, you can choose to activate/inactive InfoRSS.

Q: How can I change the background color in the menu and in the status bar ?
A: Just select the extension in the list of installed extension (menu > tool > extension) and click on "option". Then, on the third page, you can choose the background color.

Q: How does group works ?
A: Go in the option dialog (menu - tool -extension - inforss - option), click on the "feed/group" tab, click on the "new group", type the name of the new group, and then, select your RSS with the checkbox. Then click on the "Apply" button.

Q: How can I see more titles ?
A: Go in the option dialog (menu - tool -extension - inforss - option), click on show title in sub-menu:on, and click on earth icon at the bottom of the screen. The menu should show you all your RSS with a sub-menu "wait for 3 seconds...". Wait for 3 seconds and all titles should be displayed. You can click on any of them to see it in a tab of your browser.

Q: Can I control the size of the headlines area ?
A: If you locate the inforss area in the status bar, you can control the size if you are in the scrolling mode by dragging the grey spot beside the inforss icon. Otherwise, you can't.

Q: Can I set the differents options of inforss ?
A: You can use the menu > tool > extension > inforss > option menu item, or right-click (ctrl-click for Mac user) on the inforss icon to display the option dialog.

Q: How can I set the scrolling mode ?
A: You can use the menu > tool > extension > inforss > option menu item, or right-click (ctrl-click for Mac user) on the headlines to toggle to scrolling mode.

Q: I miss one headline in the scrolling area, how can I see it quickly ?
A: If you hover the mouse on the headline area and your mouse device has a scroll wheel you can move it to move backward/forward the ticker. If your mouse drive support proportional speed, the faster you move the wheel, the faster the ticker moves.

Q: How can I see the XML file of the RSS feed ?
A: Simply click on the inforss icon at the bottom of the screen, then, drag and drop an item of the menu (the title of the feed) onto the main browser window.

Q: What are the category filter ?
A: Some feeds are provided with a CATEGORY tag. You can filter (include or exclude) headllines based on the value of that tag. If you click on the categoy button, the current categories in the feed are displayed, but you can type in any categories you want.

Q: What are the quick filter ?
A: This is a full text filter on the healdine title that allow the user to quickly focus of specific headlines.

Q: Can I import feeds from another RSS agregator ?
A: Yes, you can use the import/export button in the misc tab of the option dialog. The format must be OPML

Q: Can I export feeds to another RSS agregator ?
A: Yes, you can use the import/export button in the misc tab of the option dialog. The format must be OPML

Q: Can I easily modify the current actif group ?
A: Yes, open the menu with all the feed, and drag and drop a feed onto the headline bar (which should contains the feed from the active group)

Q: How can I filter the headlines ?
A: You have filters at the feed and at the group level and both can be combined. You can have as many filter as you want per feed and group. To add filter, open the option dialog and go to the "feed/group" tab or right-click (crtl-click on mac) on the feed in the menu and select the "filter" tab. To add a filter click on the "+" button. To remove a filter, click on the "-" button in front of the filter. A filter can be active or inactive (see the checkbox in front of each filter).

Q: How can I fetch news from an HTML page ?
A: Open the Option Dialog and create a "new html feed". Type the url of the HTML page and give a name to the new feed. Then click on the "Parse HTML" button to set param for the HTML parser. You'd better know what a Reg Exp !. For the "headline", "article", ... at the bottom, you must type $1 or $2, ... depending on the position of the "()" in the Reg Exp above. You can add more info with the $#; ie. "http://www.site.com/$1". To train, you can create a html feed, and set it as:

url: http://www.rsscache.com/Section/Stats/more/767.aspx
reg exp: <tr>[^']*'([^']*)[^>]*>([^<]*)</a>[^<]*</b>[^<]*</td>[^<]*</tr>[^<]*<tr>[^<]*<td>[^<]*<small>([^<]*)</small>[^<]*</td>[^<]*</tr>[^<]*<tr>[^<]*<td>([^<]*)
headline : $2
article : $4
published date : $3
link : $1

Then, click on the "Test" button to test your Reg Exp. You can limit the parsing process to a portion of the html code with the "start" and "end" field (also Reg Exp). If you want to be helped when building your Reg Exp, locate and select the HTML code in the "source" tab, then click on the "Build" button. It will propose a good start for your Reg Exp.

Q: Some feed have a podcast feature, can I listen to them ?
A: Sure, since the 0.8.7 version, if you move the mouse over the headline bar, the tooltip will open a mini browser and you will be able to hear the podcast; A audio plugin must be installed : quicktime, or other...

Q: Can I read the news without clicking on the headline and opening a new tab ?
A: Yes, since the 0.8.7 version, you can select this feature in the option dialog. If you move the mouse over the headline bar, the tooltip will open a mini browser and you will be able to view the full article.

Q: What is this little browser in the option dialog ?
A: This new feature is one available with the new Gecko engine (in FF 1.5 or later and seaMonkey 1.0 or later). It displays the main web page of the feed. You can click on it to open it in a new browser tab.



# Troubleshooting


Q: How can I report a bug ?
A: Use the bug form (available at http://inforss.mozdev.org/bugs.html), and add it to the list. You can keep track of it from there too.

Q: When I drop new RSS on the icon, nothing append ?
A: Maybe the inforss repository is corrupted. Locate the inforss.xml file on your hard drive (in the default profile directory of Firefox) and delete it. Then restart Firefox, and try to drop another URL.

Q: The application does not display the news in the status bar ?
A: Go in the option dialog (menu - tool -extension - inforss - option), click on activity:on, and click on the "Apply" button.

Q: I have a "Your property file has a old version number" error popup when I start firefox. What append ?
A: There is a problem is version 0.8.4 and prior with feed using non latin alphabet. These make the main repository (inforss.xml) corrupted. When you see this popup, your old inforss.xml file is rename inforss_xml.inerror and a new default inforss.xml is generated. From there, you can readd your feeds or manually get them from the backup file. This problem is fixed in 0.8.5 version, but you still have to recreate your repository.

Q: I have the version 0.8.4 and everything was fine. I have upgraded to the 0.8.6 and I have some popup error (like nsIUTF8ConverterService.convertStringToUTF8 ...) when I start firefox and I can't see my feeds any more ?
A: There is a difference in the encoding of the repository between the 0.8.4 and higher. In order to fix this problem, you can open the inforss.xml file in a text editor (maybe force the encoding to ISO-8859-1), verify that the file is ok in the editor, and saved it using a "UTF-8, no BOM" encoding. This should help. If not, you can quit firefox, delete the inforss.xml file, start firefox and recreate your feed. They will be correctly encoded with the 0.8.6 version.

Q: infoRSS don't save the feed that I have added
A: Sometimes, there are some trouble with the current profile of Firefox; try to create a brand new profile to see if this fix the problem

Q: Sometime, users experiment a "repository has no properties" error. What does that means ?
A: This means that something went wrong when reading the repository. The best thing to do is to go to the option dialog, turn on all debug setting, restart FF, note all error popups and contact the author; It could be very usefull to locate the inforss.xml file on the hard drive and send it to the author. You can also delete the inforss.xml file and restart firefox. This also might append when there is a conflit with other extension. The version 0.8.7 and up should fix that.

Q: The extension slows down my browser, what can I do ?
A: The two main reasons are 1) scrolling eats a lot of CPU, especially at high scolling speed. Your can turn the scrolling off. 2) the refresh time. If you have a lot of different feeds to monitor, all active at the same time (in a group), and all with a little refresh time, it could also eat the CPU when refreshing. Try to adjust the refresh time to a proper value. By default this value is set to 2 min. Try to avoid to have all your feed set with the same value.

Q: I have set the tooltip on the headline with the "full article" option. When I move the mouse over an headline I see a mini browser, but I can't scrolling the page ?
A: Even if you see a mini browser, this browser have a tooltip behavior : when the mouse moves out, the tooltip disapears. If you have to see to full article and scroll, just click on the headline.

Q: I click on the "make current" button in the option dialog and nothing append ?
A: You have to validate with the "apply" or "ok" button any change in the option dialog, including the "make current" action.

Q: I'm having trouble with the repository, nothing is saved ?
A: It seems that the extension must be installed by the user-user himself, not an admin user on behalf the user.

Q: Each time I quit and restart FF, I see old headlines that I have already read ?
A: You have to check if the purge delay (option dialog) is not too small (ie. 1 day), or maybe the inforss.rdf is corrupted. In that case, just quit FF, delete the inforss.rdf file and restart FF.

Q: Firefox does not want to start or seems to be hang after the install of the extension ?
A: Some users seems to experiment this problem. I'm not able to reproduce it, so it's quite hard to work on it, but I was told that if you manually edit the inforss.xml file (in the profile directory of Firefox) et delete all entries except the first TAG and the last TAG (only 3 lines left), it fixes the problem.
UPDATE: The version inforss 1.0.1 should fix the problem.

Q: New version of Firefox (1.5.0.3 and upper) does not display the menu when I click on the main icon (earth) ?
A: The mouse event handling keeps changing from one version to another. In version inforss 1.1 a new option has been added in the advanced/main menu section. try the value 0 or -1.



# Security concerns


Q: Can I add RSS feed from secure url (SSL) ?
A: Yes, if the url starts with "HTTPS", you will be prompt to enter your user account and password.



