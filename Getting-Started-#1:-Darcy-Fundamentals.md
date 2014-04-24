In Darcy, the fundamental UI modelling type is a [```View```][1]. Views can be entire pages, or subsets of a page. You can model a reusable widget (say, a jQuery datatable or calendar plugin) with a View, and reuse it in other Views like you would an element. If you're modelling a web application, think of View as simply DOM. DOM is a tree structure, and a View can start at any point in the tree. That starting point is the View's [```ViewContext```][4]. 

Enough details, let's start with the most basic example, the simple page object.

## Working with elements on a View
For this example let's take a look at a simple home page where you can log in. While these examples are all examples of web sites, you'll notice the only thing web specific about these page objects might be the [```Locator```][2]s used to find the elements on screen. I say *might* because this is really up to the plugin wrapping the automation library actually finding the elements. We'll talk about that later.

```java
import static com.redhat.darcy.ui.Elements.*;

public class MyHomePage extends AbstractView {
  TextInput login = textInput(By.id("login"));
  TextInput password = textInput(By.id("password"));
  Button submit = button(By.id("submit"));

  Label errorMsg = label(By.class("error"));

  public void login(Credentials credentials) {
    login.clearAndType(credentials.login());
    password.clearAndType(credentials.password());
    submit.click();
  }
```

As you can see, we refer to elements declaratively by their element type. Each element interface has a simple and convenient API specific to that type. Folks coming from Selenium WebDriver will welcome the familiar and fluent [```By```][3] syntax for specifying locators.

## Load conditions
Often, it is necessary to make some check before interacting with a page object to ensure that it is loaded and ready to be poked at by our simulated user. Humans have the luxury of patience. Computers... not so much. With Darcy, you can say what elements to wait for with annotations. That way, whenever you are opening or transitioning to this page, Darcy will wait for those elements to be visible before letting your automation code continue.

Check out the updated example:

```java
import com.redhat.darcy.ui.RequireAll;
import com.redhat.darcy.ui.NotRequired;

@RequireAll
public class MyHomePage extends AbstractView {
  TextInput login = textInput(By.id("login"));
  TextInput password = textInput(By.id("password"));
  Button submit = button(By.id("submit"));

  @NotRequired
  Label errorMsg = label(By.class("error"));
```

As you might expect, ```RequireAll``` makes Darcy wait for all of the elements we've defined to be visible before interacting with this View. That is, except the ```errorMsg``` element, which is only present if there's an error, and so is annotated with ```NotRequired```. Alternatively, we could add a ```Required``` annotation to select elements, too, but often it's quicker to require them all and then remove a few as necessary.

 [1]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/View.java
 [2]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/Locator.java
 [3]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/By.java
 [4]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/ViewContext.java