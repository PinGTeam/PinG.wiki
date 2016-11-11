**Individual Group Meeting Log 11/11/2016**

***

**Current Issues:**

      * Google Play Services needs to be updated on Zach's machine.
      * Richard is having issues building due to a crunching issue with
        pre-generated .pngs included in android.

***

**Tasks Accomplished:**

      * Refactored code for MapActivity and UserLogin screen completely.
      * Password field has been blurred out.
      * Created event model classes for GetEvents()
      * Parsed JSON events for event model classes.
      * Added PinG launcher icon.
      * Adhered to color schema: https://github.com/PinGTeam/PinG/wiki/Color-Palette
      * Added user profile page with user profile button/icon.
      * Added new blank event creation page.
      * Researched new methods:
        -> Sliding user profile screen
        -> OnClick Event Listener for text fields
      * Began looking into user attendance system.

**Tasks unaccomplished:**

      * User profile page needs to be finalized.
      * Event creation screen must be finalized.
        -> OnClick event listeners for text field must be implemented to open time spinner.
      * Event edit screen must be implemented.
        -> OnClick event listeners for text field must be implemented to open time spinner.
      * User profile icon needs to be resized.
      * Attending system needs to be implemented.
      * Enhance the general look of the GUI.
      * Polish up the rest of the app.

***

**Methods for Next Meeting:**






**OnClick Event Listener:**
          <TextView
              android:id="@+id/text_view"
              android:text="A clickable text view"
              android:layout_width="match_parent"
              android:layout_height="wrap_content"
              android:textSize="75sp"
              android:clickable="true"
              android:onClick="perform_action"
              />
        
          public void perform_action(View v)
          {
              TextView tv= (TextView) findViewById(R.id.text_view);
              //alter text of textview widget
              tv.setText("This text view is clicked");
              //assign the textview forecolor
              tv.setTextColor(Color.GREEN);
          }


**Sliding Menu for User Profile:**

      Go to values -- dimens.xml and add the following 
      <dimen name="slidingmenu_offset">60dp</dimen> 
      <dimen name="shadow_width">15dp</dimen>
      In the 'drawable' directory, create an XML file called 'shadow.xml' and add the following
      <shape xmlns:android="http://schemas.android.com/apk/res/android" >
          <gradient
              android:centerColor="#11000000"
              android:endColor="#33000000"
              android:startColor="#00000000" />
      </shape>
      Create a dummy layout and name it 'slide_view' into which all the sliding menu content can go
      In the 'onCreate' method of the main activity, add the following
              SlidingMenu menu = new SlidingMenu(this);
              menu.setMode(SlidingMenu.LEFT);
              menu.setTouchModeAbove(SlidingMenu.TOUCHMODE_FULLSCREEN);
              menu.setShadowWidthRes(R.dimen.shadow_width);
              menu.setShadowDrawable(R.drawable.shadow);
              menu.setBehindOffsetRes(R.dimen.slidingmenu_offset);
              menu.setFadeDegree(0.35f);
              menu.attachToActivity(this, SlidingMenu.SLIDING_CONTENT);
              menu.setSecondaryMenu(R.layout.slide_view);

***