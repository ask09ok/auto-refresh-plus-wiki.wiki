> [**Options Menu**](#options-menu)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Time Interval**](#time-interval)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Default Time Interval**](#default-time-interval)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Enable Random Interval**](#enable-random-interval)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Autostart**](#autostart)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Auto Start URLs**](#auto-start-urls)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Refresh On Browser Start**](#refresh-on-browser-start)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Refresh On URLs Opening**](#refresh-on-urls-opening)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Predefined**](#predefined)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Predefined Text**](#predefined-text)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Predefined URL**](#predefined-url)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Countdown**](#countdown)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Enable Countdown Mode**](#enable-countdown-mode)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Page Monitor**](#page-monitor)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Default Target Text**](#default-target-text)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Page Monitor Pattern**](#page-monitor-pattern)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Play Sound**](#play-sound)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Sound Length**](#sound-length)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Email Alerting**](#email-alerting)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Custom Scripts**](#custom-scripts)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Execute Custom Scripts On The Page**](#execute-custom-scripts-on-the-page)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Hotkeys**](#hotkeys)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Assign Hotkeys**](#assign-hotkeys)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Reset Settings**](#reset-settings)

> [**Popup Menu**](#popup-menu)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Time Interval**](#time-interval)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Hard Refresh**](#hard-refresh)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Set Refresh Number**](#set-refresh-number)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Countdown**](#countdown)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Countdown Mode**](#countdown-mode)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Select The Specific Time**](#select-the-specific-time)\
> &nbsp;&nbsp;&nbsp;&nbsp;[**Page Monitor**](#page-monitor)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Custom Monitor**](#custom-monitor)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Monitor Full Page**](#monitor-full-page)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Auto click on link**](#auto-click-on-link)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Open link in new tab**](#open-link-in-new-tab)\
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**Find Monitor Text In**](#find-monitor-text-in)

***
<br/><br/>
# Options Menu
## Time Interval
### Default Time Interval
Sets the default time interval, in seconds, between auto-refreshes. Select from the default time interval and custom time intervals in the [Popup Menu](#popup-menu).
### Enable Random Interval
Toggles the Random Interval feature in the [Popup Menu](#popup-menu). Based on the minimum and maximum time in seconds set in the [Popup Menu](#popup-menu), ARP auto-refreshes the page at a random time within that defined range.<br/><br/>
## Autostart
### Auto Start URLs
Toggles the Autostart feature. Enter URLs one per line, separated by the enter key. The protocol of the URL (for example, http://) isn't necessary.

Toggling on Auto Start URLs doesn't auto-refresh URLs by itself; it enables [Refresh on Browser Start](#refresh-on-browser-start) and [Refresh on URLs Opening](#refresh-on-urls-opening).
### Refresh On Browser Start
Toggles Refresh On Browser Start. Initializing the browser opens an auto-refreshing tab for each URL in the **Auto Start URLs** field, refreshing on the default time interval.
### Refresh On URLs Opening
Toggles Refresh On URLs Opening. Navigating to any URL in the **Auto Start URLs** field auto-refreshes that URL on the default time interval.
<br/><br/>
<h2 id="predefined">Predefined</h2>
### Predefined Text
Toggles the Predefined Text feature. Type one or more text strings into the window, separated by the Enter key, to auto-refresh any opened pages that contain a match. Supports [regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions).
### Predefined URL
Toggles the Predefined URL feature. Redirects any auto-refreshed page to the URL in the **Predefined URL** field and begins auto-refreshing it instead of the original page. Unlike [Predefined Text](#predefined-text), you cannot enter multiple URLs in this window.<br/><br/>
## Countdown
### Enable Countdown Mode
Toggles the [Countdown](#countdown) section of the [Popup Menu](#popup-menu). Using the Countdown feature on a page begins auto-refreshing it after a certain amount of time, or at a specified time and date.<br/><br/>
## Page Monitor
![The Page Monitor Menu]
### Default Target Text
Enter one or more text strings into the window to have ARP search every auto-refreshing page for a match, or lack of a match, depending on the [Page Monitor Pattern](#page-monitor-pattern) setting. For viable formats of text to enter, refer to [Supported Expressions](https://autorefresh.io/expressions/).
### Page Monitor Pattern
### Play Sound
### Sound Length
### Email Alerting