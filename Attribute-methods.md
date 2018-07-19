> **The value in the following example is equal to the default value**

# Java Code
> If you use java setXXX method, you should call `rangeSeekBar.invalidate()` to make it work!
```
        rangeSeekBar =(RangeSeekBar)findViewById(R.id.seekbar);
       
        // RangeSeekBar attribute methods
        rangeSeekBar.setSeekBarMode(RangeSeekBar.SEEKBAR_MODE_RANGE);//SEEKBAR_MODE_SINGLE or SEEKBAR_MODE_RANGE
        rangeSeekBar.setRange(0, 100);//set min and max
        rangeSeekBar.setRange(0, 100, 10);//set min 、max、minimum interval 
        rangeSeekBar.setRangeInterval(0);//set the range interval of RangeSeekBar
        rangeSeekBar.setProgressDefaultColor(0xFFD7D7D7); //the default color of the progress bar
        rangeSeekBar.setProgressColor(0xFF4BD962); //the color of seekBar in progress
        rangeSeekBar.setProgressHeight(dp2px(2));//the progress height
        rangeSeekBar.setProgressRadius(progressHeight * 0.45f);//the progress radius
        rangeSeekBar.setTickMarkMode(RangeSeekBar.TRICK_MARK_MODE_NUMBER);//TRICK_MARK_MODE_NUMBER or TRICK_MARK_MODE_OTHER
        rangeSeekBar.setTickMarkGravity(RangeSeekBar.TRICK_MARK_GRAVITY_CENTER);// LEFT、CENTER、RIGHT
        rangeSeekBar.setTickMarkNumber(1);//The default is 1, and when it is greater than 1,it will automatically switch back to the scale mode
        rangeSeekBar.setTickMarkTextArray();//The texts displayed on the scale
        rangeSeekBar.setTickMarkTextMargin(dp(7));//The spacing between the tick mark and the progress bar
        rangeSeekBar.setTickMarkTextSize(dp(12));//tick mark text and prompt text size
        rangeSeekBar.setTickMarkTextColor(rangeSeekBar.getProgressDefaultColor());//the default value is same as progressDefaultColor
        rangeSeekBar.setTickMarkInRangeTextColor(rangeSeekBar.getProgressColor());//it just work in range && number mode now
        rangeSeekBar.setTypeface(typeFace)// set the scale text Typeface

        // RangeSeekBar other methods
        rangeSeekBar.getLeftSeekBar();//get left seekbar or single seekbar
        rangeSeekBar.getRightSeekBar();
        rangeSeekBar.setValue(0); // set left seekbar value
        rangeSeekBar.setValue(0, 100);
        rangeSeekBar.setIndicatorTextStringFormat(); //format string text like "you are %s ?"
        rangeSeekBar.setIndicatorTextDecimalFormat(); //format number text like "0.00"
        rangeSeekBar.setOnRangeChangedListener(listener);

        // RangeSeekBar#SeekBar attribute methods
        SeekBar leftSeekBar = rangeSeekBar.getLeftSeekBar();
        leftSeekBar.setIndicatorHeight();//if you want to show indicator, the indicatorHeight must > 0
        leftSeekBar.setIndicatorWidth();// default depend on the width of the indicator text
        // INDICATOR_MODE_SHOW_WHEN_TOUCH
        // INDICATOR_MODE_ALWAYS_HIDE
        // INDICATOR_MODE_ALWAYS_SHOW_AFTER_TOUCH
        // INDICATOR_MODE_ALWAYS_SHOW
        leftSeekBar.setIndicatorShowMode(SeekBar.INDICATOR_MODE_ALWAYS_HIDE);
        leftSeekBar.setIndicatorDrawableId(0);
        leftSeekBar.setIndicatorText();
        leftSeekBar.setIndicatorTextColor(Color.WHITE);
        leftSeekBar.setIndicatorBackgroundColor(getColor(R.color.colorAccent));
        leftSeekBar.setIndicatorPaddingLeft(0);
        leftSeekBar.setIndicatorPaddingRight(0);
        leftSeekBar.setIndicatorPaddingTop(0);
        leftSeekBar.setIndicatorPaddingBottom(0);
        leftSeekBar.setIndicatorMargin(0);//The progress indicates the distance between the background and the button
        leftSeekBar.setIndicatorArrowSize(leftSeekBar.getThumbSize() / 4);
        leftSeekBar.setThumbSize(dp(26));//it just work when you not use rsb_indicator_drawable
        leftSeekBar.setThumbInactivatedDrawableId(0);//the thumb inactivated is when you don't touch the thumb button
        leftSeekBar.setThumbDrawableId(R.drawable.rsb_default_thumb);

        // RangeSeekBar#SeekBar other methods
        leftSeekBar.setIndicatorTextStringFormat();
        leftSeekBar.setIndicatorTextDecimalFormat();
        leftSeekBar.setTypeface(typeFace)// set the indicator text Typeface
```

# xml code

```
<com.jaygoo.widget.RangeSeekBar
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:rsb_mode="range"
        app:rsb_min="0"
        app:rsb_max="100"
        app:rsb_range_interval="0"
        app:rsb_progress_default_color=""
        app:rsb_progress_color=""
        app:rsb_progress_height="2dp"
        app:rsb_progress_radius="0.8dp"
        app:rsb_tick_mark_mode="number"
        app:rsb_tick_mark_gravity="center"
        app:rsb_tick_mark_number="1"
        app:rsb_tick_mark_text_array=""
        app:rsb_tick_mark_text_color=""
        app:rsb_tick_mark_text_margin="7dp"
        app:rsb_tick_mark_text_size="12dp"
        app:rsb_tick_mark_in_range_text_color=""
        app:rsb_indicator_height=""
        app:rsb_indicator_width=""
        app:rsb_indicator_show_mode="alwaysHide"
        app:rsb_indicator_padding_left="0dp"
        app:rsb_indicator_padding_right="0dp"
        app:rsb_indicator_padding_top="0dp"
        app:rsb_indicator_padding_bottom="0dp"
        app:rsb_indicator_margin="2dp"
        app:rsb_indicator_arrow_size="6dp"
        app:rsb_indicator_radius="4dp"
        app:rsb_thumb_scale_ratio="1.2"
        app:rsb_thumb_size="26dp"
        app:rsb_thumb_drawable="@drawable/rsb_default_thumb"
        app:rsb_thumb_inactivated_drawable=""
    />

<com.jaygoo.widget.VerticalRangeSeekBar
         ...
        <!--same as RangeSeekBar-->
        app:rsb_orientation="left"

    />
```



