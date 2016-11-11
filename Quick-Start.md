First, add gradle dependency into your build.gradle:
```groovy
dependencies {
    compile 'com.cleveroad:slidingtutorial:1.0.6'
}
``` 

Then the only thing you need is to add a tutorial fragment via `FragmentManager`.

```java
final TutorialFragment tutorialFragment = TutorialFragment.newInstance(tutorialOptions);
getFragmentManager()
	.beginTransaction()
	.replace(R.id.container, tutorialFragment)
	.commit();
```

If you're using support fragments, here you go:

```java
final TutorialSupportFragment tutorialFragment = TutorialSupportFragment.newInstance(tutorialOptions);
getSupportFragmentManager()
	.beginTransaction()
	.replace(R.id.container, tutorialFragment)
	.commit();
```

What is `tutorialOptions` variable? It's an instance of `TutorialOptions` class that holds all settings of your tutorial. See [Configuring your tutorial with TutorialOptions] for more details.

[Configuring your tutorial with TutorialOptions]: ../../wiki/Configuring-your-tutorial-with-TutorialOptions