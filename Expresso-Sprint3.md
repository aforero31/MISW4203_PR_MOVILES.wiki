# Scripts Expresso Sprint-3

## Crear Album E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test7 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void createAlbum() {
        ViewInteraction skipBtn = onView(allOf(withId(R.id.button2), withText("Coleccionista"),isDisplayed()));
        skipBtn.perform(click());

        ViewInteraction collectorBtn = onView(allOf(withId(R.id.button6), withText("Crear Album"),isDisplayed()));
        collectorBtn.perform(click());

        onView(withId(R.id.textAlbumName)).perform(clearText());
        onView(withId(R.id.textAlbumName)).perform(typeText("Appetite for Destruction"));
        onView(withId(R.id.cover)).perform(clearText());
        onView(withId(R.id.cover)).perform(typeText("https://en.wikipedia.org/wiki/File:GunsnRosesAppetiteforDestructionalbumcover.jpg"));
        onView(withId(R.id.releaseDate)).perform(clearText());
        onView(withId(R.id.releaseDate)).perform(typeText("1987"));
        onView(withId(R.id.description)).perform(clearText());
        onView(withId(R.id.description)).perform(typeText("Debut studio album by American hard rock band Guns N' Roses"));
        onView(withId(R.id.genre)).perform(clearText());
        onView(withId(R.id.genre)).perform(typeText("Hard Rock"));
        onView(withId(R.id.recordLabel)).perform(clearText());
        onView(withId(R.id.recordLabel)).perform(typeText("Geffen Records"));
        onView(allOf(withId(R.id.createAlbumBtn), withText("Crear Album"),isDisplayed())).perform(click());
    }
}
```

## Add Track E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test7 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void createAlbum() {
        ViewInteraction skipBtn = onView(allOf(withId(R.id.button2), withText("Coleccionista"),isDisplayed()));
        skipBtn.perform(click());

        ViewInteraction collectorBtn = onView(allOf(withId(R.id.button6), withText("Crear Album"),isDisplayed()));
        collectorBtn.perform(click());

        onView(withId(R.id.textAlbumName)).perform(ViewActions.typeText("Appetite for Destruction"));
        onView(withId(R.id.cover)).perform(ViewActions.typeText("https://en.wikipedia.org/wiki/File:GunsnRosesAppetiteforDestructionalbumcover.jpg"));
        onView(withId(R.id.releaseDate)).perform(ViewActions.typeText("1987"));
        onView(withId(R.id.description)).perform(ViewActions.typeText("Debut studio album by American hard rock band Guns N' Roses"));
        onView(withId(R.id.genre)).perform(ViewActions.typeText("Hard Rock"));
        onView(withId(R.id.recordLabel)).perform(ViewActions.typeText("Geffen Records"));
        onView(allOf(withId(R.id.createAlbumBtn), withText("Crear Album"),isDisplayed())).perform(click());
    }
}
```
