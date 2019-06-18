# Custom(自定义)

RangeSeekBar exposes almost all attributes and methods,so it supports free customization.
The [VerticalRangeSeekBar](https://github.com/Jay-Goo/RangeSeekBar/blob/master/RangeSeekBar/src/main/java/com/jaygoo/widget/VerticalRangeSeekBar.java) and [VerticalSeekBar](https://github.com/Jay-Goo/RangeSeekBar/blob/master/RangeSeekBar/src/main/java/com/jaygoo/widget/VerticalSeekBar.java) are good examples of customization.

RangeSeekBar几乎暴露出所有属性和方法，因此它支持自由定制。 [VerticalRangeSeekBar](https://github.com/Jay-Goo/RangeSeekBar/blob/master/RangeSeekBar/src/main/java/com/jaygoo/widget/VerticalRangeSeekBar.java) 和 [VerticalSeekBar](https://github.com/Jay-Goo/RangeSeekBar/blob/master/RangeSeekBar/src/main/java/com/jaygoo/widget/VerticalSeekBar.java)是很好的自由定制的例子。

# Main Methods(主要的方法)

## RangeSeekBar

- `onDrawTickMark(Canvas canvas, Paint paint)` Draw the tick mark. 绘制刻度相关 
- `onDrawProgressBar(Canvas canvas, Paint paint)` Draw the progress bar. 绘制进度条相关
- `onDrawSteps(Canvas canvas, Paint paint)` Draw the steps views. 绘制分步的View 
- `onDrawSeekBar(Canvas canvas)` Draw the left and right SeekBar. 绘制左右SeekBar 

## RangeSeekBar

- `onDrawThumb(Canvas canvas)` draw the thumb button. 绘制按钮 
- `onDrawIndicator(Canvas canvas, Paint paint, String text2Draw)` Draw the indicator. 绘制指示器相关
- `draw(Canvas canvas)` Draw the SeekBar. 绘制SeekBar



