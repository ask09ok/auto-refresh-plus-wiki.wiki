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
The options menu lets you configure settings for features in the popup menu. You can also set default parameters for various fields in the popup menu, and even enable entirely new features for it.
## Time Interval
Lets you set the default time interval between autorefreshes, as well as toggle the random interval feature on or off. For more information on the time interval, go to the Popup Menu Time Interval section.
### Default Time Interval
Sets the default time interval, in seconds, between autorefreshes. The default time interval appears as an editable field in the popup menu's **Time Interval** section, below the preset **Time Interval** options.
### Enable Random Interval
Toggles the random interval feature. **Random Interval** doesn't appear as an option in the popup menu unless this option is toggled on. For more information on the random interval, go to the Popup Menu Time Interval section.<br/><br/>
## Autostart
Lets you toggle autostart for chosen URLs. Autostart autorefreshes URLs you type into the field under certain conditions, like when the browser initializes or when you navigate to an autostart URL.
### Auto Start URLs
Toggles the autostart feature. Enter URLs you want to autostart one per line, separated by the enter key. The protocol of the URL (for example, http://) isn't necessary.

Turning on this toggle doesn't autostarting the URLs by itself. Instead, it enables autostarting them with **Refresh on Browser Start** and **Refresh on URLs Opening**.
### Refresh On Browser Start
Toggles autorefreshing **Auto Start URLs** on browser start. Upon initializing, the browser will open an autorefreshing tab for each URL on the default time interval.
### Refresh On URLs Opening
Toggles autorefreshing **Auto Start URLs** when you navigate to them. Navigating to any of the URLs in the **Auto Start URLs** field will autorefresh that URL on the default time interval.
<br/><br/>
<h2 id="predefined">Predefined</h2>
Lets you toggle options that modify ARP's behavior automatically depending on text strings or URLs you enter. Neither predefined text nor predefined URL appears in the popup menu even when toggled on.
### Predefined Text
Toggles the predefined text feature. You can type one or more text strings into the **Predefined Text** field, separated by the Enter key. After the predefined text feature is toggled on, the browser automatically autorefreshes any opened pages that contain one or more matches. 

For a list of viable text string formats, [refer to Supported Expressions](https://autorefresh.io/expressions/).
### Predefined URL
Toggles the predefined URL feature. You can type a URL into the **Predefined URL** field. Unlike in the **Predefined Text** field, you can't enter multiple URLs in this field. After you toggle on the predefined URL feature, any autorefreshing tab will redirect to the URL in the **Predefined URL** field and autorefresh it instead of the original page. If the **Predefined URL** field is empty, tabs autorefresh as normal.<br/><br/> 
## Countdown
The **Countdown** button only appears in the popup menu when **Enable Countdown Mode** is toggled on.
### Enable Countdown Mode
Toggles the countdown section in the popup menu. Using the countdown feature on a page begins autorefreshing it after a custom amount of time, or at a specified time and date. For more information on countdown, go to the Popup Menu Countdown section.<br/><br/>
## Page Monitor
The page monitor feature lets you monitor an autorefreshing tab for one or more text strings. For example, you could search for "IN STOCK" on the page of an online store item that's sold out. After the page monitor finds a match in a tab, it focuses that tab. For more information on the page monitor, go to the Popup Menu Page Monitor section.
### Default Target Text
Enter one or more text strings into the window to have ARP search every autorefreshing tab for a match to any of the strings. For viable formats of text to enter, refer to [Supported Expressions](https://autorefresh.io/expressions/).
### Page Monitor Pattern
Lets you choose whether to be notified when ARP finds the target text or when it loses the target text. For example, you can enter "Out of Stock" into the **Default Target Text** field and choose to be notified when the target text is lost.
### Play Sound
You can choose to have ARP play a sound when a match is found, in addition to focusing the tab. You can select between playing no sound (the default), a one second long chime, a six second long tune, or a sound of your own choosing from a URL. You can also select the desired volume for the sound, and test out the sound as well.
### Sound Length
Lets you choose how long the sound chosen in **Play Sound** will play when the page monitor finds a match. By default, the sound will loop until you click the **Auto Refresh Plus** extension button in the Extensions bar, but you can also choose to make it play just once, or for a length of time of your choosing.
### Email Alerting
Enter an email address to have ARP send an email notification to it when a match is found. You can only enter one address.<br/><br/>
##Custom Scripts
##Hotkeys
##Reset settings
Click the **Reset Settings** button to reset all ARP settings to their default. This button does not ask for confirmation after you click it, so be absolutely certain you want to reset your settings before clicking.

---

## Time Interval
When you activate auto-refresh for a tab, it automatically refreshes at a set interval until the tab is closed or you open the Popup Menu and click the **Stop** button. 

Keeping the tab open but navigating to a new URL, whether by manually navigating to one or clicking a link, doesn't stop auto-refreshing the tab. It resets the existing time interval and auto-refreshes the new URL instead.