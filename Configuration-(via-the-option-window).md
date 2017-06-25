:toc:

:toc-title:

This page is very incomplete. I'm writing it as I go through the code

# How to get the option window

You can do any of:

* Right click the inforss icon on the status bar (or headline bar) - this opens the options window with the currently selected feed in the feed / group popup
* Go to the addons page and click 'options' under inforss reloaded
* If you've dragged the inforss icon onto a toolbar from the 'customise toolbar' screen, you can click that icon.
* Right click a feed from the popup - this opens the option window with the feed you picked displayed in the feed/group popup

# Basic Tab
## Feed/Group
## General

* InfoRSS activity: If set to off, this will hide all of the headline bar apart from the main icon. This might be of some use if the headlines are in the status bar.
* Hide viewed headlines: If set to on, then once you have clicked on a headline, it will no longer display in the headline bar.
* Hide old headlines: If set to on, then headlines that haven't been clicked on will eventually no longer display in the headline bar.
* Use local history to hide read headlines: If set to on, then infoRSS will remember all headlines on which you've clicked, in order to not redisplay them when firefox gets restarted.
* Popup message with new headline: When a new headline is found, a little toast is displayed in the bottom right corner of the screen
* Play sound with new headline: When a new headline is found, a sound is played
* Tooltip on headlines: Select one of the options to control what is displayed in the tooltip when you mouse over a headline. Note that although 'full article' displays a mini browser with the whole page, you can't actually do anything in there, as it's a tooltip
* Display full article: Control how the full article is displayed when you click on a headline.
* CPU utilisation: Controls how friendly infoRSS when it is processing feed input. This basically provides a level of backoff between processing each item received from a feed.

## Headlines area
* Location - Controls whether the headlines are in the status bar, in a toolbar at the top of the page, or in a toolbar at the bottom of the page
* Collapse bar if no headline - If you have the headlines in the status bar, this will cause the headline area to shrink to fit the actual headlines.
* Mouse wheel scrolling - if you use the mouse wheel, you can scroll your headlines forwards or backwards, by pixel (actually, the scrolling increment specified below), by pixels (10 times the scrolling increment) or by entire headlines. This is irrespective of whether you have scrolling enabled below.
* Scrolling headlines - can be not scrolling (in which case you need to use the mouse wheel to see other headlines once the headline area is full up), scrolling, or fading between headlines (only really useful if you are displaying headlines in the status bar)
  * Scrolling speed - a number from 1 to 30. 30 is fastest (and uses most resource). When fading between headlines, this controls the fade speed.
  * Increment - may be 1, 2 or 3. The number of pixels to scroll
  * Stop scrolling - if set, then scrolling will be suspended whilst the mouse is over a headline.
  * Direction - You can scroll left or right. 
* Cycling feed/group
  * Cycling delay
  * Next feed/group
  * Cycling within group
* Icons in the headline bar - this allows you to select which of 14 optional icons appear in the headline bar after the headlines (placed to the right so they don't flap around!).
  * "ban" - marks the headline as read without reading it
  * < - go to the previous feed (???)
  * = - pause scrolling
  * > - go to the next feed
  * ....


## Headlines style

# Advanced Tab
## Default values
## Main menu
## Repository
## Synchronisation
## Report
## Debug

