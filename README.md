Please know that original source is [namu.wiki](https://namu.wiki/w/Family%20Link/%EC%9A%B0%ED%9A%8C%20%EB%B0%A9%EB%B2%95/).
Translated with AI!

# Overview

A page covering methods to bypass **Family Link**.

Because it is developed directly by **Google** (which develops **Android**) rather than being a third-party app, it cannot be bypassed using Safe Mode or similar tricks that work on external control apps. Rather than merely blocking access to Android, the Android system itself stops functioning.

As with other parental control apps, **methods may not work depending on the phone model or environment.**

For reference, if an app has an embedded **web viewer** (such as **KakaoTalk**, **Instagram**, **X**, or **Naver**—though these are often blocked too, so other methods are recommended), you can usually access the internet through it.

---

# System Level

## Refresh (One UI 9.0 or higher)

After rebooting a Galaxy device, quickly open the parental control / Family Link app, enter **Daily limit**, and immediately press the **Back** button around 100 times or more. When the parental control icon disappears from the top notification bar, you can use the phone normally. This is a one-time bypass that only works once, reverts after some time, and does not work if you hold down power to turn it off and on again (since One UI 9+ bypasses are scarce, feel free to add more if you know them).

If you keep repeating this process and get a message saying settings cannot be opened, tap **Close app** and reopen the parental control app. If you then repeat entering **Daily limit** and immediately pressing **Back** 200+ times again, it often stays unlocked without reverting over time. However, even after 100+ tries, the success rate is low (around 2 in 10), so keep trying to raise your odds.

On some smartphones, it locks immediately upon reboot and cannot be used.

## Refresh (Android 16 or lower)

When restarting a phone, permissions momentarily default to **Always allowed**. Immediately as it turns on, open Family Link, tap the three dots at the top, rapidly tap **Refresh** around 30 times (tip: around 130 times is best—check once after ~100 refreshes and do 30 more for the highest chance), and exit Family Link so loading fails and bypasses restrictions. At this point, you may see *"Cannot use camera due to security policy"* and lose camera access (this won't appear if the camera is set to Always allowed). Use shortcuts like **Settings > Useful features > Side button > Double press** to open parental controls as fast as possible after rebooting. Because it often re-locks unexpectedly afterward, you will need multiple attempts. It's hit-or-miss, though bypassing works **even as of November 2026 if it is not One UI 9**. Occasionally only some apps lock while others unlock; even if unlocked, taking a photo with the camera can re-lock it. *(Note: This method is less likely to work now because lock enforcement was changed to trigger even mid-bypass, and subsequent updates—including iOS 9 / One UI updates—patched it; if it fails too often, try the alternatives below.)*

Although blocked for time limits, it still works for **Downtime** (watching the notification icon helps; if the parental control icon appears right away, keep tapping until it disappears, or if it doesn't appear immediately, repeat for 4 minutes without downtime triggering to bypass it).

On Android 17 or higher, the Family Link UI was updated so it's possible with very low odds. However, on **One UI 9.0 or higher**, Family Link's refresh button disappears, making refresh-based bypasses impossible.

Still, there is a workaround: opening the **Daily limit** or **Bedtime** tab triggers a refresh, so turning the phone off and on and repeatedly entering and exiting the **Daily limit** tab can bypass it (though success rates aren't high).

Now it's mostly blocked and doesn't work. However, you can still occasionally bypass it by turning on **Airplane mode**, rebooting, immediately opening parental controls, tapping **Refresh** 2–3 times, exiting (using the **Exit** button, not **Back**), and re-entering to refresh 2–3 times for about 50–55 cycles! (Earlier it was mentioned that the parental control icon disappears—that happens when bypassing during downtime; during active hours when downtime is off—e.g., 7:00 AM to 10:00 PM if downtime ends at 7 and locks at 10—the icon often stays visible even when bypassed. Lately, the icon often stays visible during both downtime and active hours.) Since it re-locks within a few hours, just bypass it again when it locks.
:)

## Spare / Burner Phone

Another option is preparing a spare phone as a secondary device, though it costs money.

If budget is tight, buying an inexpensive entry-level budget phone or getting a high-value device from overseas direct-purchase sites like Temu is one way. However, card payments or international orders carry a high risk of getting caught via payment alert texts or notifications on a parent's banking app or phone, so be very careful with payment methods and purchasing.

If you have an old phone left over after upgrading, keep it instead of throwing it away in case of emergencies. Prepare a plausible excuse ahead of time in case your parents find it—such as studying online lectures or keeping it as a collectible—to avoid interrogation. (Saying you borrowed it from a friend—and pretending to return it only to get it back later—can also work.) Finding a working spare phone left unused by a family member at home is the luckiest case.

Signing into a spare phone with a new Google account lets you bypass all Family Link time limits, website blocks, and restrictions from your main device.

## Device Reset

This is the most basic method. Unlike a factory reset that wipes all data, a device reset can preserve data. Close all apps first, as resetting with certain apps open can erase everything.

## Bypassing Family Link Device Registration

After installing Family Link, entering the child's birth date and link code registers the device—but gaining family manager privileges in Google beforehand prevents Family Link device registration. Setting your birth date to age 20 or older can bypass Family Link device registration. However, because this prevents Family Link from activating in the first place, parents will notice it isn't active and may install **stronger countermeasures** such as **MobileFence**.

## Converting a Family Link Account to a Standard Account

With this method, only the account becomes a standard account, and restrictions like time limits often remain in most cases. Still, many permissions open up without parental approval, such as purchases, app installations, and creating a YouTube account.

Using the parent account, set the age to just under 14 (since you cannot set it to 14 or older directly, set it right before 14 and wait until the birthday passes). After a few days, a notification arrives at the child's email about converting to a standard account. Follow that notification's steps—though a notification is also sent to the parent, which you can clear by taking your parent's phone and deleting the email.

If no notification arrives after changing the age to 14 or older, try visiting [this page](https://families.google.com/graduation), though some accounts won't work. Give it a try anyway.

## Reset

### Removing Family Link

Sign in to the parent's Family Link account, turn off all restrictions, and remove Family Link for the parent account. A notification goes to the parent immediately upon completion—delete that notification to cover your tracks.

## Stopping Supervision

Adding your own account (age 14+) that has parental controls and stopping supervision removes it right away. However, it notifies the parent and works during initial setup steps. Sometimes an access code is requested—see [this link](https://www.avast.com/ko-kr/random-password-generator#android) for reference—and you must enter the parent's password.

## Completely Removing Family Link

Before starting, check the prerequisites: your parent rarely opens the Family Link app, you know the parent account password, and there is no two-factor authentication on the parent account. Meeting these conditions gets you halfway there. *(Note: If account sync is on, you may have to sign in with the synced account—turn sync off first.)*

This method completely removes Family Link, so you must accept the risks if caught.

Based on Android 12:

1. Connect any computer to the phone with a charging cable. *(Only on Samsung One UI 3 or higher; skip step 1 on One UI 3 or lower.)*
2. Turn off the phone.
3. Enter Recovery Mode to perform a factory reset. *(Phones with Family Link cannot factory reset from standard Settings.)*
4. On models with a physical Home button, hold **Home + Volume Up + Power** simultaneously for about 7 seconds.
5. On models with a Bixby button, hold **Bixby + Volume Up + Power** simultaneously for about 7 seconds.
6. On models with neither a physical Home button nor a Bixby button, hold **Volume Up + Power** simultaneously for about 7 seconds.
7. Once in Recovery Mode, use **Volume Up / Down** to highlight **Wipe data/factory reset**.
8. Press **Power** to select it, highlight **Factory data reset / Yes** on the confirmation screen, and press **Power**. Once **Complete** appears at the bottom, select **Reboot system now** to boot up.
9. Complete the initial setup prompts as you prefer.
10. When prompted to sign in, enter the Family Link-managed account and password. When asked whether to use the previous account, tap **Add new account** on the left.
11. Sign in with a Google account aged 18 or older to remove Family Link.

Tested on a **Galaxy S25** running **Android 15** only: after a factory reset as above, you can bypass FRP using the lock screen password without logging into the parent account.

## Deleting / Deactivating Account

Deleting (deactivating) a Google account disables supervision without automatically removing Family Link. Once the account deletion process starts, signing back into that deleted Google account cancels deletion, restores supervision, and puts Family Link in a state where it can be removed. *(Watch out—if your parent opens the app or checks Gmail, they will see the child account marked for deletion.)* Since creating a new account on Google right then can show the child account, create the new account using **Samsung Internet**.

**Creating an account without Family Link:** Enter any name, enter a birth date for age 14 or older, and leave phone number, recovery email, and similar fields blank.

## Using an Access Code

Get a 6-digit code from a device signed in with the parent account (via the Family Link app on your parent's phone or by visiting the [Family Link website](https://familylink.google.com) on a PC) to unlock it. Note that the code changes on the hour every hour and uses an **OTP** mechanism that works even without internet access. *(Useful during bedtime when Wi-Fi or mobile data is off and changes your parent hasn't applied via the app leave your phone unusable—just remember to delete search history since it gets recorded.)*

Unlocking with an access code logs usage just like unlocking from your parent's phone, so if your parent checks screen time often, it won't do much good.

If all else fails, you can try guessing a random access code—but the odds are like winning the lottery, so don't take that seriously.

## Parent's Google Account Password

This works when installing an app prompts for a password. Screen-recording the password entry is currently blocked and no longer works.

Open the Play Store, tap Install on any app, and start screen recording. Go to your parent and ask them to install that app. *(If they approve remotely, it won't work—have them type the password directly.)* Once they install it, stop the recording and scrub through it slowly to spot the password. *(No longer works.)*

An easier alternative: if your parent reuses the same password across logins, finding just one of those passwords can reveal the Google account password.

Another way is if your parent wrote the Google account password in a notes app where anyone can see it once the phone is unlocked—sneak a look when unlocked. If caught, improvise an excuse—if you can't, well, **game over**.

While every method here is risky and tricky, the results are reliable and can unlock **every lock** in Family Link. Still, using it too often can bring **serious consequences**, so mix it with other methods. *(The biggest key with these is getting lucky.)*

## Methods Requiring Advanced Hardware Work

The two methods below involve hardware work that is difficult for younger users who make up most Family Link users.

**Just know that these methods exist, and do not attempt them unless you have technical expertise** *(doing so could damage the device)*.

### Motherboard Replacement

Since Family Link data is stored on the motherboard's storage, replacing the motherboard solves it. You can have a service center replace it or do it yourself. For DIY replacements, motherboards for most models can be bought on sites like **AliExpress** depending on the model. You would heat the phone to soften adhesive, pry open the back cover, and swap the motherboard—though there is a high risk of breaking the phone, in which case it will appear permanently powered off to your parents.

### Rooting

This requires rooting apps like Magisk, flashing at the bootloader level, and using a computer. While this trips **Knox's** eFuse *(officially "triggered")*, you can freely adjust time limits or bonus time. However, until the motherboard is replaced, biometrics, Secure Folder, Samsung Wallet, Samsung Health, and similar features are permanently disabled on that device, free warranty/service support is voided, and lack of experience can brick the device. Bootloader flashing also requires **OEM Unlock**, which is in Developer options—but is often hidden or blocked, making this method unavailable on many devices.

After the **One UI 8.0** update, Samsung devices removed OEM unlock code, so this method cannot be used unless downgrading to **One UI 7.0** firmware on the same SW REV or using a 7.0 bootloader.

---

# OS Level

## Temporary Disable

Apps inside Secure Folder that can uninstall apps—such as **Apktool M** or **Alliance Shield**—can uninstall updates for the system parental control component. Once updates are removed, it says Family Link is updating (which won't happen if auto-updates are turned off in Google Play). At that point, Developer options and similar settings unlock—including removing the OEM unlock block—allowing factory resets at will and unlocking everything except work profile creation.

## Assistant Menu

Assistant Menu had to be enabled before the **2026/5/20** update (currently blocked, based on **Galaxy S24**).

While the phone is unlocked, go to **Settings > Accessibility** and turn on **Assistant Menu**. A small floating Assistant Menu appears in the top-right corner and remains even when Downtime starts. Turning on the screen and tapping **Home** in Assistant Menu can take you to the home screen. *(On **One UI 8.5 or higher**, tapping Home throws an error and fails to reach the home screen, so it's blocked.)*

However, mashing Back and Home or otherwise spamming inputs can occasionally push it to the home screen. From there, your main bypass option is Settings, so check **Family Link / Bypass Methods / Settings**.

## Samsung Kids

This lets you keep using the phone after screen time runs out. Newer Samsung phones usually come with **Samsung Kids** pre-installed *(unless blocked by a parent)*. Search for and enable **Samsung Kids** so **Kids** appears in the top notification area.

When activating Kids for the first time, complete a brief initial setup, enter Samsung Kids where various kids' apps appear, open the Phone app inside it, and tap **Allow** to finish setup. Before the phone locks, tap **Kids** to enter and press **Emergency call**—due to an app crash behavior, Samsung Kids won't close.

In Samsung Kids, open **My browser**, go to **Add allowed sites**, and unlock guardian verification using your pattern (your device unlock password). Enter the URL of a site you want (such as YouTube) and allow it. You can watch YouTube this way, though **Samsung Kids Browser** will show up under **Samsung Kids** in screen time stats.

## Lock Screen

First, trace your pattern unlock password and hold your finger fixed on the screen. With your other hand, press **Back** and rapidly tap the **Clock** button while keeping your finger on the pattern. A bug can unlock the screen into the clock screen, letting you tap a widget on the clock to open its associated app.

## Split Screen

Open one app you want to use alongside one **Always allowed** app that doesn't count toward time limits. Focus on the app you want to use, leave it still, and tap the **Always allowed** app once only when watching video or reading text to save a little time.

A similar trick without split screen uses the **Recents** button (the three lines to the left of Back and Home at the bottom). This works for reading text, not games. Open the app, press **Recents**, and read *(on tablets, Recents shrinks the window and distorts text, so a phone is recommended)*, only tapping into the app when scrolling down. This can save a fair amount of app time.

## Pop-up View

Similar to the split-screen time-saving trick above: open the app you want to use in **Pop-up view** first, with an **Always allowed** app running in the background. Switching an app and parental controls between split screen and pop-up view occasionally stops app time from counting down, letting you use that app unlimited in pop-up view. Another variation: keep an **Always allowed** app (like Clock) open, launch YouTube via a workaround, drag the pop-up window over the Clock app, turn off the screen, wait ~3 seconds, turn it back on, and use the app—the background app consumes time instead of the pop-up app.

## On Xiaomi Smartphones

You need at least one unlimited app by default. Tap the **Available apps** button that appears, go to **Settings**, and search for **Privacy Policy** (or **Policy** if it doesn't show up). Among the results, tap the one with a gray background and a phone-like icon. Ignore the long text and scroll all the way down, tap **View previous versions**, and select **v20251128**. In the long text that follows, under **8. Third-party websites and services**, click the link to **Google's Privacy Policy**. A nine-dots menu icon should appear at the top (if it doesn't respond, scroll slightly and tap it), revealing **YouTube**—tap it and you're in. Because it runs in a web view rather than a standalone app, time still ticks down; if you use it, avoid asking for extra time, since it already counts as used time and leaves 0 minutes remaining, which can give you away.

### Second Space

On **Xiaomi** phones running **MIUI 12 or higher**, you can use **Second Space** to bypass Family Link. Go to **Settings > Special features** or open the **Security** app to use it.

## Secure Folder

---

# App Level

## Using Gallery Settings

Access sites like YouTube or Instagram through the **Privacy Policy** inside **Gallery** settings—scroll down inside the privacy policy and links for YouTube, Instagram, and others appear.

## Bypassing Using the Settings App

## Bypassing Using the Internet Access Method

This is a common way to browse using third-party apps when no browser is available or you don't want browser usage noticed. Also, on a Galaxy phone, adjusting **Date and time** can lift Downtime. If the phone is completely locked, open Family Link during Downtime, tap the three dots at the top, and tap the **`<`** button at the bottom to jump into the Galaxy Settings app.

---

# Bypassing with the Back Button

Right before the phone locks, open one app you want to keep using after it locks. Pressing **Back** at the exact moment time runs out and the phone locks can sometimes lag and let you back in. Keep in mind you cannot switch to other apps, and the moment you close or exit that app, it locks immediately and you can't get back in.

---

# Past Methods

Go to namu_old.md!

---
