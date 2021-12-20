# Summary

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_img_1.png)

This Plugin gives you the ability to manually or automatically skip the ‘Intro’ sequences and ‘credit/end’ sequences on TV Episodes.


# Technologies
The core technologies used to identify the timings are split into two areas :-



## ChromaPrint

This is part of the ffmpeg toolset (https://ffmpeg.org/ffmpeg-all.html#chromaprint-1) and is used to create an Audio Fingerprint (FP) of the first 15-20 minutes of the TV show and a second FP for the last 5 minutes of the TV show.  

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
>
>![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_introskip_3.png)
>
>  
>A summary report is also available to view those results which as not 100% for that season, allowing you to quickly identify possible ‘mis-identified’ items.
>
>![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_introskip_2.png)

## Black Frame Detection

This is used for two purposes. 

a) Many shows do not use the same ‘End Credit’ music/theme and thus trying to use Chromaprint for ‘End Credits’ will result in zero matches.  

b) The use of a Black (empty) Frame is commonly used as the end of the content and the start of Credits, so this can be an extremely accurate way of identifying when the credits start.  A combination of both (as we do) ensures that we have the best chance of correctly identifying the credits without accidently cutting off further content.

> ### Requirements
> Again this uses the ffmpeg toolset (https://ffmpeg.org/ffmpeg-filters.html#blackdetect), however, this task is EXTREMLY CPU INTENSIVE and there is no known way to reduce the CPU usage (this is an ffmpeg limitation) so even though the process is at ‘low priority’ it WILL have an impact on your system as you will see the CPU hit 100% for long periods.  Disk I/O is also used as it has to read the last 5 mins of each file but this is minor vs the CPU usage.
> Limitations / Expectations
> Detection accuracy is again not 100% but it should be very good. As with the Intro’s we have provided a very neat way of viewing results (showing the exact Frame thumbnail if required) and you can Edit these as required.  

# First Time Setup & Use

<This section describes the first time tasks needed to get the database created>

## Scheduled Tasks

Once the Plugin has been installed, a new section will be created in 'Emby/Dashboard/Advanced/Scheduled Tasks' - this comprises of 4 main tasks -

> ### 1. Episode Audio Fingerprinting
This is the task to create the Chromaprint from the episode Audio and save it into the Introskip database.  This is the first of two key tasks that are needed for Introskip to function.  This can be run on a schedule or run on demand - see **** <Episode Audio Fingerprinting> < Link Req****

> ### 2. Episode Sequence Detection
 *** < we probably want to rename this - I removed the word Title - as this does both Intro and End TITLE sequences? **
This is a task that follows the Epsidoe Audio Fingerprinting.  You can automatically run it by selecting 'Run detection tasks when fingerprinting is complete' in the Advanced section *** LINK Req here ***  This is the second of the two key tasks, and is used to create the actual 'timings' from the Audio Fingerprints created in the first task.   This can be run on a schedule or run on demand - see **** <Episode Audio Fingerprinting> < Link Req**** but is usually run following Task 1 above.

> ### 3. IntroSkip Chapter Insertion - _Optional_

This is an optional task that can be enabled in 'Advanced Settings'.  Emby uses 'Chapter Points' in normal use that allow you to skip to a Chapter during or prior to playback.  If Intro and/or End Credit details are found in episodes, then new chapters are created and timings recalculated to accommodate these chapters.   See 'Chapters' *** LINK Required

> ### 4. Introskip Statistics - _Optional_

This is an optional task that can be enabled in 'Advanced Settings'.  Depending on the size of your TV collection, you could have hundreds or thousands of episodes that need to be analysed.  Reviewing all of these shows/seasons and episodes may be a huge task - so this Statistics task is used to create a report that alerts you to shows/seasons where the success rate is not 0% (for nothing identified) or 100% (everything identified).  See 'Statistics' *** LINK Required 

# Settings

There are 5 configuration tabs within the Introskip Plugin -

## Intros

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_intros.png)

This tab is where you can review and edit if necessary the results from the main Fingerprint & Detect tasks 

## Chapters

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_chapters.png)

*** Chapter details here ...

## Advanced

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_advanced.png)

*** Advanced Details here ...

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

## Auto Skip

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_autoskip.png)

**** Auto Skip details go here ..

## Statistics

![](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/wiki_header_stats.png)

*** Stats details go here ..

# Logging / Logs

Logging details go here - Ie when to use debug, how sections have their own titles and what they mean etc ...
