You can specify custom tutorial layout. All you need is:

1. Create your own XML layout for tutorial page. See our layout [here](https://github.com/Cleveroad/SlidingTutorial-Android/blob/master/lib/src/main/res/layout/st_fragment_presentation.xml).
1. Extend your tutorial fragment from `TutorialFragment` or `TutorialSupportFragment`.
1. Override all [this getters](https://github.com/Cleveroad/SlidingTutorial-Android/blob/master/lib/src/main/java/com/cleveroad/slidingtutorial/TutorialFragment.java#L182-L205) and provide proper resource IDs.
1. ....
1. Profit