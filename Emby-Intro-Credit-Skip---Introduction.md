# Summary

This Plugin gives you the ability to manually or automatically skip the ‘Intro’ sequences and ‘credit/end’ sequences on TV Episodes.

# Requirements
The core technologies used to identify the timings are split into two areas :-

## ChromaPrint

This is part of the ffmpeg toolset (https://ffmpeg.org/ffmpeg-all.html#chromaprint-1) and is used to create an Audio Fingerprint (FP) from **part** of the source file according to the following rules -

* Episodes up to 15 minutes will have an FP duration of the first **8** minutes
* Episodes more than 15 minutes but less than 40 minutes will have an FP duration of the first **15** minutes
* Episodes over 40 minutes will have an FP duration of first **20** minutes 

It is important that the version of ffmpeg you are using (as bundled with Emby) supports Chromaprint - it if does not, then you will see the following banner. See [Updating FFMPEG](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#my-version-of-ffmpeg-is-listed-as-being-not-compatible-) in the FAQ for solutions.

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_ffmpeg_requirements.PNG)

This is then used to compare against other FP’s for that shows entire Season.  

If parts of the FP ‘match’ – then the assumption is that it is a repeat Audio segment and thus flagged as an ‘Intro’ and/or ‘End Credits’  for each respective FP.

> ### Requirements
> Each media file has to be read, a FP created, and then added into a database before any sort of Detection can begin.  
> This process is very disk intensive and the initial process of creating all the fingerprints could take hours or even days, depending on how many TV shows and seasons you have obviously.  
>Once the FP task is complete, the Detection task may also take some time but this is more CPU intensive as it is doing many complex mathematical calculations to identify the matches.
> Limitations / Expectations
> Detection accuracy is not 100%, this is because any sounds that are ‘close’ to the Intro may be picked up as Intro’s or if Intro’s ‘differ’ in even audio pitch or are shortened for example, then the algorithm will not identify them.  
>
>The ‘balance’ of accuracy is something we have worked hard to get right – but our expectations is approx. 80% accuracy.
> The good news is we have provided a very neat way of viewing results (showing the exact Frame thumbnail if required) and you can Edit these as required.

> ### Known Limitations
> Due to this process needing exclusive lock on the database, when this task is running, the [Auto-Skip](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#auto-skip) functionality is temporarily disabled.

## Black Frame Detection

This is used for two purposes. 

a) Many shows do not use the same ‘End Credit’ music/theme and thus trying to use Chromaprint for ‘End Credits’ will result in zero matches.  

b) The use of a Black (empty) Frame is commonly used as the end of the content and the start of Credits, so this can be an extremely accurate way of identifying when the credits start.  A combination of both (as we do) ensures that we have the best chance of correctly identifying the credits without accidently cutting off further content.

> ### Requirements
> Again this uses the ffmpeg toolset (https://ffmpeg.org/ffmpeg-filters.html#blackdetect), however, this task is EXTREMLY CPU INTENSIVE and there is no known way to reduce the CPU usage (this is an ffmpeg limitation) so even though the process is at ‘low priority’ it WILL have an impact on your system as you will see the CPU hit 100% for long periods.  Disk I/O is also used as it has to read the last 5 mins of each file but this is minor vs the CPU usage.
> Limitations / Expectations
> Detection accuracy is again not 100% but it should be very good. As with the Intro’s we have provided a very neat way of viewing results (showing the exact Frame thumbnail if required) and you can Edit these as required.  

# First Time Setup & Use

Once the Plugin has been installed, the Introskip Plugin [Settings](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#settings) will be available in _'Emby\Dashboard\Advanced\Plugins'_ and new [Scheduled Tasks](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#scheduled-tasks---intro-skip) will be created in _'Emby/Dashboard/Advanced/Scheduled Tasks'_

# Scheduled Tasks - **Intro Skip**

This comprises of 4 main tasks -

> ## 1. Episode Audio Fingerprinting
This is the task to create the Chromaprint from the episode Audio and save it into the Introskip database.  This is the first of two key tasks that are needed for Introskip to function.  This can be run on a schedule or run on demand 
[Fingerprinting / Chromaprint](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#fingerprinting--chromaprint)

> ## 2. Episode Sequence Detection
This is a task that follows the Episode Audio Fingerprinting.  You can automatically run it by selecting 'Run detection tasks when fingerprinting is complete' in the Advanced section [Detection after FP](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#automatic-detection-after-fp)  This is the second of the two key tasks, and is used to create the actual 'timings' from the Audio Fingerprints created in the first task.   This can be run on a schedule or run on demand - see but is usually run following Task 1 above.  
[Intro using Chromaprint](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#intro-detection-using-chromaprint)
[End Credit using Chromaprint](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#credit-detection-using-chromaprint)
[End Credit using Black Frame Detection](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#credit-detection-using-black-frame-detection)

> ## 3. IntroSkip Chapter Insertion - _Optional_

This is an optional task that can be enabled in 'Advanced Settings'.  Emby uses 'Chapter Points' in normal use that allow you to skip to a Chapter during or prior to playback.  If Intro and/or End Credit details are found in episodes, then new chapters are created and timings recalculated to accommodate these chapters.
[Chapters](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#chapters-1)

> ## 4. Introskip Statistics - _Optional_

This is an optional task that can be enabled in 'Advanced Settings'.  Depending on the size of your TV collection, you could have hundreds or thousands of episodes that need to be analysed.  Reviewing all of these shows/seasons and episodes may be a huge task - so this Statistics task is used to create a report that alerts you to shows/seasons where the success rate is not 0% (for nothing identified) or 100% (everything identified).
[Statistics](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/Emby-Intro---Credit-Skip#statistics)

# Settings **Overview**

There are 5 configuration tabs within the Introskip Plugin -

## Intros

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

## Chapters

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

## Advanced

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_advanced.PNG)

*** Advanced Details here ...

## Auto Skip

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

## Statistics

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_stats.PNG)

*** Stats details go here ..

# Logging / Logs

Logging details go here - Ie when to use debug, how sections have their own titles and what they mean etc ...

# Frequently Asked Questions (FAQ)

FAQ Q&A's here..

### **My version of FFMPEG is listed as being not compatible ?**

As of 21/12/20021, the current _Windows_ Emby Release does not include the required Chromaprint libraries.  You can copy the ffmpeg binaries from the Emby BETA version to solve this - you'll need to copy **ffmpeg.exe, ffdetect.exe and ffprobe.exe** located in the Emby _system_ folder.  We suggest you make a copy of the existing binaries first - simply rename them to .old files before copying over the new ones.

# Details of functions

## Fingerprinting / Chromaprint

## Intro Detection using Chromaprint

## Credit Detection using Chromaprint

## Credit Detection using Black Frame Detection

## Chapters

### Chapter Report and how to correct Chapters 

## Advanced

### Recommended and maximum settings

### Fast Detection

### New Episodes

### Automatic Detection after FP

### Exclude TV Shows

## Auto Skip

### Auto Skip Title Sequence

### Auto Skip End Credit Sequence

### Do not Auto Skip Episode 1 in each Season

### Auto Skip Messaging

### Auto Skip Language & duration

### Auto Skip Permissions / Users

******************

# Chef Edits here (temp)...

* Open the plugin configuration page
![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_img_3.png)

* Select the "Advanced" settings tab
* ![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_img_4.png)

Note: Due to the intensity of of each of the scanning tasks, lower powered machines (such as NAS) should keep default values.

## Maximum series to Chromaprint at once
>This settings will allow you to choose how many series the plugin will create fingerprints for at once.

## Maximum series to attempt intro detection at once
>This setting allows the user to choose how many series to process intro detection for at once.

## Fast Detection
By default this is turned off. Extremely low powered machines may turn this option On. 

### Off (recommended): 
>The sequence detection will be calculated and compared using sampling weights, creating best possible outcomes for the chromaprint comparisons. 
>Also, black frame detection will be used to find the absolute start time for end credits.

### On: 
>Sequence detection will take the very first valid comparison. Black frame detection is not used. Sequence detection results drop dramatically.
