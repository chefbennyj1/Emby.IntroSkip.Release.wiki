There are 5 configuration tabs within the Introskip Plugin -

## 1. Intros

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_intros.PNG)

> Review

This tab is where you can review and edit if necessary the **results** from the main Fingerprint & Detect tasks.  Until you have run the Fingerprinting and Detection tasks - all shows will display having 'No Intro' and No End Credit'

> Image Generation

The images you see are the actual frame grabs from that EXACT location in the source file - therefore, they may take a few seconds to display.  If you are running on slow or remote storage, then you may cache the images by using the 'Cache Table Images' slider - and the next time, then will load faster.

> Modify

Any timing can be modified by over typing it and then selecting the SAVE button - the image will automatically update itself based on the new timing.  You may edit multiple items and then select the SAVE ALL button - all images will be updated.

An intro or end credit can be removed(or manually added) by changing the _Has Intro_ or _Has Credit_ dropdown value.  Setting to FALSE will reset the timings.

> Reset

You can RESET the entire SEASON if required by using the 'Reset Season' button - use with caution but timings will be regenerated on the next scheduled FP and Detect tasks (or manually run).

<show example page>

## 2. Chapters

Depending on the client being used and the Emby released being used - chapters can be used to skip to various parts of the Episode - these may be hard set chapter points from the original source media, or they may be auto generated chapters every 5 minutes.

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_chapters_sliders.PNG)

> Show Chapter Markers

When turned on - Introskip adds to these chapter points if an Intro and/or End Credit Sequence exist - and names them accordingly.

> Enable Auto Image Extraction

New thumbnail images need to be created for the Chapter points - so by turning this on, it will force these to be created immediately after the new Chapter points have been inserted, otherwise they will be created when the normal Emby Auto Image Extraction task runs. 

> Examples

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_chapters_title.PNG) ![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_chapters_credits.PNG)

If you have [Auto Skip](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#auto-skip) turned on then these chapters will be auto skipped anyway, but if you do not, then you can simply skip that Intro/End Credit by just using the 'Next Chapter' button. 

> Unprocessed Chapters

This section will list any episodes where Chapters were unable to be inserted.  This is usually caused by poor chapter points in the original files - such as a single chapter point.

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_chapters_bad.PNG)

## 3. Advanced

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_advanced.PNG)

*** Advanced Details here ...

## 4. Auto Skip

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_autoskip.PNG)

Auto Skip can be configured to instruct any emby client to 'skip' the detected Intro and/or End Credits.

There are 4 configuration options -

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_autoskip_sliders.png)

> Auto Skip Title Sequences

This will automatically skip detected Intro's for each Episode.  Skip timings are indicated on the 'Intro's' Tab. <LINK>

> Auto Skip Credit Sequence

This will automatically skip detected End Credits for each Episode.  Skip timings are indicated on the 'Intro's' Tab. <LINK>

> First Episode

Select this option is you wish to NOT skip the first episode in a new Season.  This also serves to inform you that you are now watching a new Season.

> Message

To avoid possible confusion, when turned on, a message will be displayed to advise the user (see below) what has just happened -

Browsers will show a discreet message in the bottom left hand corner -

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_autoskip_intro.PNG) ![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_autoskip_credits.PNG)

AndroidTV (Shield/FireTV etc) will shows a more positive message in the centre of the screen -

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_autoskip_android_intro.png)

The message duration can be changed if required -

> Message Language

This is the language the Auto Skip messages are displayed in.  It is a global setting.

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_autoskip_language.png)

> Message Duration

This is the length of time the message stays on the screen.

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_autoskip_msg_duration.png)

> Users

The Auto Skip features can be turned on and off for each User if required.  Add using the + and remove using the Bin Icon.

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_autoskip_users.png)

> ### Known Limitations
> When the [Fingerprint/Detect tasks](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#chromaprint) are operational, the Auto-Skip functionality is temporarily disabled until they have completed.

## 5. Statistics

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_stats.PNG)

*** Stats details go here ..