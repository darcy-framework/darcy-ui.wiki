In Darcy, the fundamental UI modelling type is a [```View```][1]. Views can be entire pages, or subsets of a page. You can model a reusable widget (say, a jQuery datatable or calendar plugin) with a View, and reuse it in other Views like you would an element. If you're modelling a web application, think of View as simply DOM. DOM is a tree structure, and a View can start at any point in the tree. That starting point is the View's [```ElementContext```][4], which we'll learn more about later. 

Enough details, let's start with the most basic example, the simple page object.

## Extend AbstractView


## Elements as fields
For this example let's take a look at a simple home page where you can log in.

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
    // TODO: Return an instance of the next page object
  }
}
```

As you can see, we refer to elements declaratively by their element type. Each element interface has a simple and convenient API specific to that type. For example, a TextInput has a clearAndType method, while a Button does not. Folks coming from Selenium WebDriver will welcome the familiar and fluent [```By```][3] syntax for specifying locators. For web-specific locators, see [darcy-web][5]'s [```By```][6] extension.

As in WebDriver's PageFactory, elements are _lazily loaded_, that is, no attempt is actually made to find that element until a method is called on the element reference instance. If the element is not found then, an exception will be thrown, _unless_ the method called was ```isDisplayed```. ```isDisplayed``` will never throw an exception: it will just return false.

## Defining elements at runtime

## Almost done

## Next steps

 [1]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/View.java
 [2]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/Locator.java
 [3]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/By.java
 [4]: https://github.com/darcy-framework/darcy/blob/master/src/main/java/com/redhat/darcy/ui/ElementContext.java
 [5]: https://github.com/darcy-framework/darcy-web/
 [6]: https://github.com/darcy-framework/darcy-web/blob/master/src/main/java/com/redhat/darcy/web/By.java