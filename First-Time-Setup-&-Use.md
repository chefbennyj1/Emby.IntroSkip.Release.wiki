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