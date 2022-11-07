# Scripts Expresso

## Listar Albumes E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test1 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void mainActivityTest2() {
        ViewInteraction skipBtn = onView(allOf(withId(R.id.button), withText("Usuario Visitante"),isDisplayed()));
        skipBtn.perform(click());

        ViewInteraction usVisBtn = onView(allOf(withId(R.id.button3), withText("Albums"),isDisplayed()));
        usVisBtn.perform(click());

        //Validar como probar que existe resultado de la consulta
        ViewInteraction imageView = onView(allOf(withId(R.id.textView6), withText("Artista: Rubén Blades Bellido de Luna"))).check(matches(isDisplayed()));
        imageView.check(matches(isDisplayed()));
    }

    @Test(expected = PerformException.class)
    public void itemWithText_doesNotExist() {
        // Attempt to scroll to an item that contains the special text.
        onView(ViewMatchers.withId(R.id.albumsRv))
                // scrollTo will fail the test if no item matches.
                .perform(RecyclerViewActions.scrollTo(
                        hasDescendant(withText("not in the list"))
                ));
    }
}
```
## Detallar álbum E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test2 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void albumDetail() {
        ViewInteraction usVisBtn = onView(allOf(withId(R.id.button), withText("Usuario Visitante"),isDisplayed()));
        usVisBtn.perform(click());

        ViewInteraction albumsBtn = onView(allOf(withId(R.id.button3), withText("Albums"),isDisplayed()));
        albumsBtn.perform(click());

        ViewInteraction imageView = onView(allOf(withId(R.id.textView6), withText("Artista: Rubén Blades Bellido de Luna"))).check(matches(isDisplayed()));
        imageView.perform(click());
    }
}

```

## Listar Artistas E2E Test

```
@LargeTest
@RunWith(AndroidJUnit4.class)
public class Test3 {

    @Rule
    public ActivityScenarioRule<MainActivity> mActivityTestRule = new ActivityScenarioRule<>(MainActivity.class);

    @Test
    public void listArtists() {
        ViewInteraction usVisBtn = onView(allOf(withId(R.id.button), withText("Usuario Visitante"),isDisplayed()));
        usVisBtn.perform(click());

        ViewInteraction artistsBtn = onView(allOf(withId(R.id.button4), withText("Artistas"),isDisplayed()));
        artistsBtn.perform(click());

        // ViewInteraction imageView = onView(allOf(withId(R.id.textView6), withText("Artista: Rubén Blades Bellido de Luna"))).check(matches(isDisplayed()));
        onView(allOf(withId(R.id.textView6))).check(matches(isDisplayed()));
    }
}
```



