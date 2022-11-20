# Scripts Expresso Sprint-2

## Detallar Artista E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test4 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void artistDetail() {
        ViewInteraction usVisBtn = onView(allOf(withId(R.id.button), withText("Usuario Visitante"),isDisplayed()));
        usVisBtn.perform(click());

        ViewInteraction artistsBtn = onView(allOf(withId(R.id.button4), withText("Artistas"),isDisplayed()));
        artistsBtn.perform(click());

        ViewInteraction imageView = onView(allOf(withId(R.id.textView1a), withText("Rubén Blades"))).check(matches(isDisplayed()));
        imageView.perform(click());
    }
}
```

## Listar Coleccionistas E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test5 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void listCollectors() {
        ViewInteraction usVisBtn = onView(allOf(withId(R.id.button), withText("Usuario Visitante"),isDisplayed()));
        usVisBtn.perform(click());

        ViewInteraction artistsBtn = onView(allOf(withId(R.id.collectors_button), withText("Coleccionistas"),isDisplayed()));
        artistsBtn.perform(click());

        onView(allOf(withId(R.id.collector_item_name))).check(matches(isDisplayed()));
    }
}
```

## Detallar Coleccionista E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test6 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void collectorDetail() {
        ViewInteraction usVisBtn = onView(allOf(withId(R.id.button), withText("Usuario Visitante"),isDisplayed()));
        usVisBtn.perform(click());

        ViewInteraction artistsBtn = onView(allOf(withId(R.id.collectors_button), withText("Coleccionistas"),isDisplayed()));
        artistsBtn.perform(click());

        ViewInteraction imageView = onView(allOf(withId(R.id.collector_item_name), withText("..."))).check(matches(isDisplayed()));
        // imageView.perform(click());
    }
}
```
