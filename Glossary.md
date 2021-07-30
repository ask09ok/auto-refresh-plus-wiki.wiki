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
The option menu lets you configure settings for features in the popup menu. You can also set default parameters for various fields in the popup menu, and even enable entirely new features for it.
## Time Interval
Lets you set the default time interval between autorefreshes, as well as toggle the random interval feature on or off. For more information on the time interval, go to the Popup Menu Time Interval section.
### Default Time Interval
Sets the default time interval, in seconds, between autorefreshes. The default time interval appears as an editable field in the popup menu's **Time Interval** section, below the preset **Time Interval** options.
### Enable Random Interval
Toggles the random interval feature. **Random Interval** won't appear as an option in the popup menu unless this option is toggled on. For more information on random interval, go to the Popup Menu Time Interval section.<br/><br/>
## Autostart
Lets you toggle autostart for chosen URLs. Autostart autorefreshes URLs you type into the field on certain conditions, like when the browser initializes or when you navigate to an autostart URL.
### Auto Start URLs
Toggles the autostart feature. Enter URLs you want to autostart one per line, separated by the enter key. The protocol of the URL (for example, http://) isn't necessary.

Turning on this toggle doesn't autostarting the URLs by itself. Instead, it enables autostarting them with **Refresh on Browser Start** and **Refresh on URLs Opening**.
### Refresh On Browser Start
Toggles autorefreshing **Auto Start URLs** on browser start. Upon initializing, the browser opens an autorefreshing tab for each URL, refreshing them on the default time interval.
### Refresh On URLs Opening
Toggles autorefreshing **Auto Start URLs** when you navigate to them. Navigating to any of the URLs in the **Auto Start URLs** field autorefreshes that URL on the default time interval.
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


---

## Time Interval
When you activate auto-refresh for a tab, it automatically refreshes at a set interval until the tab is closed or you open the Popup Menu and click the **Stop** button. 

Keeping the tab open but navigating to a new URL, whether by manually navigating to one or clicking a link, doesn't stop auto-refreshing the tab. It resets the existing time interval and auto-refreshes the new URL instead.