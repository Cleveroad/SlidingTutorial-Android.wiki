Instances of `IndicatorOptions` class hold settings for page indicator. To create a new instance of this class you should do this:

```java
final IndicatorOptions indicatorOptions = IndicatorOptions.newBuilder(context)
	.setElementSize(...)
	.setElementSizeRes(...)
	.setElementSpacing()
	.setElementSpacingRes(...)
	.setElementColor()
	.setElementColorRes(...)
	.setSelectedElementColor()
	.setSelectedElementColorRes(...)
	.setRenderer(...)
	.build();
```

| Method | Description |
| ---    | ---         |
| `setElementSize(Res)` | Set the size of non-selected element.
| `setElementSpacing(Res)` | Set the size of spacing between elements.
| `setElementColor(Res)` | Set the color of non-selected element.
| `setSelectedElementColor(Res)` | Set the color of selected element.
| `setRenderer` | Set a custom renderer for indicator. There are two implementations of `Renderer` interface that available out of the box: <br /><ul><li>[Circle indicator]</li><li>[Square indicator]</li></ul>If you want to create your own `Renderer` look at this custom implementations in the sample app: <br /><ul><li>[Rhombus indicator]</li><li>[Drawable indicator]</li></ul>

All methods are optional.

[Circle indicator]: https://github.com/Cleveroad/SlidingTutorial-Android/blob/master/lib/src/main/java/com/cleveroad/slidingtutorial/Renderer.java#L54-L63
[Square indicator]: https://github.com/Cleveroad/SlidingTutorial-Android/blob/master/lib/src/main/java/com/cleveroad/slidingtutorial/Renderer.java#L70-L77
[Rhombus indicator]: https://github.com/Cleveroad/SlidingTutorial-Android/blob/master/sample/src/main/java/com/cleveroad/slidingtutorial/sample/renderer/RhombusRenderer.java
[Drawable indicator]: https://github.com/Cleveroad/SlidingTutorial-Android/blob/master/sample/src/main/java/com/cleveroad/slidingtutorial/sample/renderer/DrawableRenderer.java