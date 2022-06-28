Updated - 01/06/2022 - Added Credit Markers 

The Introskip Plugin has been updated to work with the Emby Core Introskip Client Updates and you now have the option to use the manual 'Skip Intro' button instead of using the Auto-Skip feature and on the Android TV Beta client, the Credit Marker is also used to trigger the 'Next Up' on screen display.

**Please note - as this functionality requires the use of Emby Premier in the Core system, this also applies to the functionality on just the 'button' in the Introskip Plugin.**

**!! The Introskip schedule in the Core Library Options should NOT be enabled at the same time as the Plugin !!**

## Intro Markers

You will now see the 'Skip Intro' button for the entire duration of the Title Sequence chapter :

![https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/marker1.PNG](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/marker1.PNG)

Note the 'Skip Intro' Button ..

![https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/marker2.PNG](https://github.com/chefbennyj1/Emby.IntroSkip.Release/blob/main/marker2.PNG)

.. it disappears at 4:26

If you have Auto-Skip enabled, then you will not see this button as it will skip the entire Intro anyway.

## Credit Markers

Note - As of 28/06/2022 - OSD Function Only Available in the Android TV Client (Shield/FireTV) v2.0.75+

For Credits - you will see the 'Next Up' on screen display (OSD) appear on the detection point from the Plugin.  ie if the credits started at 3 mins from the end, then you can manually skip to the next episode without having to wait for the standard 30 second 'Next Up' OSD to appear :)

As with Intro's - If you have Auto-Skip enabled (for credits), then you will not see the OSD anyway as it will skip to the next Episode anyway.

## How To Use

Ensure you tick the 'Add Chapters' option - as this is the process that adds the required markers into the Core Emby database - [Chapters](https://github.com/chefbennyj1/Emby.IntroSkip.Release/wiki/3.-Settings#2-chapters)

If you have not enabled the 'Enabled Auto Image Extration' in the Chapter options - then you'll need to run this yourself (or let Emby do it if scheduled) otherwise the images will not show. 

**New items will automatically get the markers added as part of the process** but for EXISTING items there needs to be an IMPORT process detailed below -

1. For each TV Series where you want the manual 'skip intro' button - then you need to manually Refresh (image refresh NOT required) the metadata on that item.  This can be done at library, show or episode level. This REMOVES the previously inserted 'Title Sequence/Credit Sequence' Chapters (assuming you added them in the first place by using this option..) and resets them back to default.    

**WARNING - Any Metadata that is NOT locked, will be refreshed the same as if you did this outside of Introskip.**
 
**WARNING - This task could take a long time - depending on the size of your library.**

2. Once all the required items have been refreshed (reset) then you need to re-run the IntroSkip 'Chapters' task that will re-insert all the previously added Title Sequence and End Sequence Chapters PLUS it will also add all the necessary hidden Introskip Core chapters :)    This should be a very quick task - 5-10 seconds or quicker.

Any MANUALLY edited changes made with the IntroSkip Plugin will be imported as part of the above process.

If you don't want the 'Skip Intro' button - then just carry on using the Plugin as you did before - Importing is OPTIONAL.

Once 'imported' then any further manual edits in the Introskip Plugin will need to be re-imported into the Core database by refreshing the Item or Shows etc.  Currently this is a known limitation.

**WHY do I need to refresh the Metadata ?**

The core introskip feature is using the chapters mechanism to store the (hidden) introskip markers, we are importing them when we create the 'Title Sequence' and 'Credit Sequence' chapter markers.   If those 'Chapters' already exist - then we will not import the hidden markers - thus needing to refresh the metadata to 'clear' them.   

If they do not exist in the first place, then there is no need to clear/refresh anything but currently you WILL need to run the Chapters task to get the hidden markers imported - this will add the Title Sequence and Credit Sequence chapters as well.

There are no plans to remove the Sequence Chapters as part of the Import process.

**Clients**

[Client Update List on Emby Core Forums](https://emby.media/community/index.php?/topic/107673-testing-intro-skipping/&do=findComment&comment=1133913)

As this is a Core Feature, we are bound by the updates they have made to the clients - but as of 23/05/2022 it is know to work on -

* ET (Emby Theatre)
* iOS (beta)
* Roku (beta)
* Samsung Tizen (1.2.7)
* Browser (Chrome/Edge/Firefox)
* Xbox (1.1.411)
* Android (beta)
* Android TV (beta) - the only client to currently include the Credit Marker skip as well.







