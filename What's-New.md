### Behaviour changes

* By default action bar **`displayHomeAsUp`** will be set to `true` when **`exitOnClose`** of window is set to `false` or not defined.

* Setting **`Ti.UI.TabGroup.translucent`** will not only update the more tab navigation bar's `translucent` property, but will also update the tabBar's `translucent` property.

### Bug fixes 

* [TIMOB-12646](https://jira.appcelerator.org/browse/TIMOB-12646)

### Ti.Platform

* **carrier / getCarrier()**

Returns user's the network carrier / operator name.

* **dateFormat / getDateFormat()**

Returns the device's date format based on user settings or current locale.

### Ti.UI.WebView

* **headers / setHeaders(Object) / getHeaders()** 

Add custom headers to the WebView request, similar to [Titanium.Network.HTTPClient.setRequestHeader()](http://docs.appcelerator.com/platform/latest/#!/api/Titanium.Network.HTTPClient-method-setRequestHeader) **(iOS only)**.

### Ti.UI.TableView

* **filterText / setFilterText(String) / getFilterText()**

Same as `Ti.UI.ListView.searchText`

* **keepSectionsWithNoRowsInSearch / setKeepSectionsWithNoRowsInSearch(Boolean) / getKeepSectionsWithNoRowsInSearch()**

Exclude sections with no rows in it after filter is applied. **(iOS only. On Android all sections are just a row with special className. It can be filtered out when filterAttribute exists)**

### Ti.UI.TableViewRow

* **selectionAsOverlay / setSelectionAsOverlay(Boolean) / getSelectionAsOverlay()**

Enables or disables the native selection style as mentioned in [TIMOB-12646](https://jira.appcelerator.org/browse/TIMOB-12646). 

### Ti.UI.ListItem

* **selectionAsOverlay**

Enables or disables the native selection style as mentioned in [TIMOB-12646](https://jira.appcelerator.org/browse/TIMOB-12646) for ListView. 

### Ti.UI.Picker.showTimePickerDialog(Config)

* **Additional Properties**
  
  * minutesInterval - Number

### Ti.UI.Window

* **translucent / setTranslucent(Boolean) / getTranslucent()**

Request for translucent action bar, **must be set before opening the window** [Checkout at Android Developer Website](https://developer.android.com/reference/android/support/v4/view/WindowCompat.html#FEATURE_ACTION_BAR_OVERLAY)

* **barColor / setBarColor(String) / getBarColor()**

Sets the initial action bar background color. After opening the window should use `Ti.Android.ActionBar.backgroundColor`.

* **titleAttributes / setTitleAttributes(TitleAttributes) / getTitleAttributes()**

**TitleAttributes**
 * title - (String) title for action bar
 * subtitle - (String) subtitle for action bar
 * font - (Object) [Titanium Font Object](http://docs.appcelerator.com/platform/latest/#!/api/Font).
 * color - (String) color for the title / subtitle

Sets the initial action bar title & subtitle attributes. After opening the window should use `Ti.Android.ActionBar.setTitleAttributes` for title / `Ti.Android.ActionBar.setSubtitleAttributes` for subtitle.

* **statusBarColor / setStatusBarColor(String) / getStatusBarColor()**

Sets the status bar color on Android 5.0 and up.

### Ti.Android.ActionBar

* **customView / setCustomView(Ti.Ui.View) / getCustomView()**

Support custom view on action bar

* **setDisplayShowCustomEnabled(Boolean)**

Enable or disable custom view set on action bar

* **backgroundColor / setBackgroundColor(String)**

Apply the custom background color of the action bar.

* **titleAttributes / setTitleAttributes(TitleAttributes)**
* **subtitleAttributes / setSubtitleAttributes(TitleAttributes)**

Apply custom font & color for action bar's title / subtitle

**Usage**
 `Ti.Android.currentActivity.getActionBar().setTitleAttributes({
  title : "Custom Title",
  font : {
   fontFamily: "Roboto-Bold"
  },
  color: "#000000"
});`

### Ti.App

* **registerFont(Ti.Filesystem.File [, String])**
  * Ti.Filesystem.File - File pointing to a font 
  * String (optional) - Should be postscript name of the font file in iOS. Can be any name on Android. By default it will use the file's name itself for registering the font.

* **unregisterFont(Ti.Filesystem.File [, String])**
  * Ti.Filesystem.File - File pointing to a font 
  * String (optional) - The name used to register the font.By default it will use the file's name itself for registering the font.

Support dynamic font installation / uninstallation on iOS and Android.

**Note:** `Ti.App.registerFont` should be called every time when you open the app. The registration is valid util `Ti.App.unregisterFont` is called or the app is killed.
 
**Usage**

`Ti.App.registerFont(Ti.Filesystem.getFile(Ti.Filesystem.applicationDataDirectory, "Roboto-Regular.ttf"));`
`Ti.UI.createLabel({
  text: "using roboto regular",
  font: {
   fontFamily: "Roboto-Regular",
   fontSize: 17
  }
});`

* **keyboardVisible / getKeyboardVisible()**

Extend the support for Android. iOS is already supported.

* **hideKeyboard()**

Support for hiding keyboard on both iOS and Android

* **fireSystemEvent(Type [, Ti.UI.View|String])**

Add second parameter for `Ti.App.fireSystemEvent` method while using `Ti.App.iOS.EVENT_ACCESSIBILITY_LAYOUT_CHANGED` and `Ti.App.iOS.EVENT_ACCESSIBILITY_SCREEN_CHANGED`

### Ti.App.Android

* **EVENT_ACCESSIBILITY_FOCUS_CHANGED**

Constant to be used with system event. [Checkout at Android Developer Website](http://developer.android.com/reference/android/support/v4/view/accessibility/AccessibilityEventCompat.html#TYPE_VIEW_ACCESSIBILITY_FOCUSED)

* **EVENT_ACCESSIBILITY_VIEW_FOCUS_CHANGED**

Constant to be used with system event. [Checkout at Android Developer Website](http://developer.android.com/reference/android/view/accessibility/AccessibilityEvent.html#TYPE_VIEW_FOCUSED)

**Usage**

`Ti.App.fireSystemEvent(Ti.App.Android.EVENT_ACCESSIBILITY_FOCUS_CHANGED, Ti.UI.View)`
`Ti.App.fireSystemEvent(Ti.App.Android.EVENT_ACCESSIBILITY_VIEW_FOCUS_CHANGED, Ti.UI.View)`
`Ti.App.fireSystemEvent(Ti.App.Android.EVENT_ACCESSIBILITY_LAYOUT_CHANGED, Ti.UI.View)`
`Ti.App.fireSystemEvent(Ti.App.Android.EVENT_ACCESSIBILITY_SCREEN_CHANGED, Ti.UI.View)`

### Ti.UI.Button

* **backgroundSelectedColor / setBackgroundSelectedColor(String) / getBackgroundSelectedColor()**
  
Support backgroundSelectedColor on iOS. For this to take effect properly button `style` should be set to `Titanium.UI.iPhone.SystemButtonStyle.PLAIN`

* **selectedColor / setSelectedColor(String) / getSelectedColor()** 

Support selectedColor on Android

### Ti.UI.Switch

* **trackShape / setTrackShape(int) / getThumbShape()**

Apply a shape drawable for track of the switch. Internally calls [SwitchCompat.setTrackDrawable](http://developer.android.com/reference/android/support/v7/widget/SwitchCompat.html#setTrackDrawable(android.graphics.drawable.Drawable))

**Usage**

`Ti.UI.Switch.setTrackShape(Ti.App.Android.R.drawable.custom_track)`

* **thumbShape / setThumbShape(int) / getThumbShape()**

Apply a shape drawable for thumb of the switch. Internally calls [SwitchCompat.setThumbDrawable](http://developer.android.com/reference/android/support/v7/widget/SwitchCompat.html#setThumbDrawable(android.graphics.drawable.Drawable)))

**Usage**

`Ti.UI.Switch.setThumbShape(Ti.App.Android.R.drawable.custom_thumb)`

* **trackTintColorOn / setTrackTintColorOn(String) / getTrackTintColorOn()**
* **trackTintColorOff / setTrackTintColorOff(String) / getTrackTintColorOff()**
* **thumbTintColorOn / setThumbTintColorOn(String) / getThumbTintColorOn()**
* **thumbTintColorOff / setThumbTintColorOff(String) / getThumbTintColorOff()**

Optionally apply a custom color for both checked and unchecked states of the shapes in the drawable.

All the above properties are specific to Android platform, applied only when `Ti.UI.Switch.style` is `Ti.UI.Android.SWITCH_STYLE_SWITCH`

### Ti.UI.Android.ProgressIndicator

* **color / setColor(String) / getColor()**
* **font / setFont(Font) / getFont()**

### Ti.Calendar

* **ACCESS_NONE**
* **ACCESS_FREEBUSY**
* **ACCESS_READ**
* **ACCESS_RESPOND**
* **ACCESS_OVERRIDE**
* **ACCESS_CONTRIBUTOR**
* **ACCESS_EDITOR**
* **ACCESS_OWNER**
* **ACCESS_ROOT**

Constants to be used with `createCalendarOptions.accessLevel` **(Android only)**.

* **createCalendar(createCalendarOptions)**

Creates a new local calendar and returns the newly created calendar object.

**Usage**
 `Ti.Calendar.createCalendar({
	accountName : "Titanium",
	name : "ticalendar",
	color : "blue",
	accessLevel : Ti.Calendar.ACCESS_OWNER 
 });`

 `accountName` and `accessLevel` are allowed on Android only. 

### Ti.Calendar.Calendar

* **accountName / getAccountName()**
* **accountType / getAccountType()**

returns the `account_type` and `account_name` for the calendar **(Android only)**.

* **remove()**

Deletes the calendar object.

### Ti.Calendar.Event

* **remove()**

Deletes the event from calendar.