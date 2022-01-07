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