* [Why does the Page Monitor's Auto Clicker not work sometimes?](#why-does-the-page-monitors-auto-clicker-not-work-sometimes)
* [Can Auto Refresh Plus (ARP) fill out captchas for me?](#can-auto-refresh-pro-fill-out-captchas-for-me)
* [What permissions does ARP require?](#what-permissions-does-auto-refresh-pro-require)
* [Why are my Page Monitor emails going into my spam box?](#why-are-my-page-monitor-emails-going-into-my-spam-box)
* [Why doesn't clicking the ARP extension button stop the Page Monitor notification chime?](#why-doesnt-clicking-the-arp-extension-button-stop-the-page-monitor-notification-chime)

---

### Why does the page monitor's auto clicker not work sometimes?

The auto clicker feature is still in development. The feature may not work on certain web pages.

If you encounter a link that doesn't work, please follow these steps to send us a bug report:

1. Go to the [Contact us](https://autorefresh.io/contact/) page of the ARP website.
2. Fill in the **Name** and **Email** fields.
3. Select **Bug Report** from the **Select Reason** dropdown menu.
4. Fill in the **Subject** field.
5. Fill in the **Message** field with the details of your Page Monitor search, such as the URL you were refreshing, the URL you were attempting to auto click, the target text/[regular expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) you were using, and the auto clicker options you had selected.
6. Click **Submit**.

Support will review the report and get back to you as soon as possible. 
<br/><br/>

### Can Auto Refresh Plus (ARP) fill out captchas for me?

Sadly, no. ARP only refreshes webpages, and cannot be used to pass captcha tests.
<br/><br/>  
  
### What permissions does ARP require?

ARP requires access to your [browsing history](https://developer.chrome.com/docs/extensions/reference/history/) to search for text in websites. ARP also requires access to [notifications](https://developer.chrome.com/docs/extensions/reference/notifications/) to notify you for events like the page monitor feature finding a match, or the countdown feature reaching zero.
<br/><br/>

### Why are my page monitor emails going into my spam box?

Email providers may flag ARP's email alert feature as suspicious activity and relegate your alerts to the spam folder. Prevent this by safelisting ARP's email server, autorefresh.io. For example, follow the following steps to safelist ARP's email server on Gmail.

1. Click the **"Show search options"** icon at the right of the **Search mail** field.
2. Type autorefresh.io into the **From** field.
3. Click **Create filter**.
4. Select **Never send it to Spam**.
5. Click **Create filter**.

![""](https://i.imgur.com/OtIbWlD.gif)

### Why doesn't clicking the ARP extension button stop the page monitor notification chime?

When set to play a sound on finding a match using the page monitor feature, you can stop the notification sound early by clicking on the ARP extension button. Sometimes, however, clicking the button won't stop the sound; this is [due to a Windows 10 bug](https://bugs.chromium.org/p/chromium/issues/detail?id=1142152) that needs to be fixed on the operating system end. 

In the meantime, if you encounter this bug, you can click the ARP extension button and then click the **Stop Sound** button (the speaker icon with a line through it) to manually stop the notification sound.


---
<br/><br/>
If you have further questions, please [contact](https://autorefresh.io/contact/) ARP for more help by choosing **General Inquiry** from the **Select Reason** dropdown. We'll get back to you as soon as possible.