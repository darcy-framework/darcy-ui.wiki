# Architectural Overview

First, it is critical you understand [darcy's domain model](http://darcy-framework.gitbooks.io/automating-applications-with-darcy/content/getting_started/darcy_fundamentals.html).

Key classes:
- [`View`][View.java]: Top level interface for page objects.
- [`AbstractView`][AbstractView.java]: Entry-point for writing a page object; allows consumers to declare elements as fields and use annotations to describe load conditions.
- [`Locator`][Locator.java]: A strategy for finding something inside of a Context.
- [`By`][By.java]: Factory methods for various Locators (inspired by WebDriver's By class).
- [`Context`][Context.java]: Something that can find other things using a locator.
- [`ElementContext`][ElementContext.java]: Can find elements.
- [`ElementSelection`][ElementSelection.java]: Selections are used to fluently pick out types of things you are trying to find. An element selection has default methods for the various element types.
- [`Elements`][Elements.java]: Defining elements as fields means doing so without a Context. So, dynamic proxies are used that can have their context lazily assigned.

[View.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/View.java
[AbstractView.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/AbstractView.java
[Locator.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/Locator.java
[By.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/By.java
[Context.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/Context.java
[ElementContext.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/ElementContext.java
[ElementSelection.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/ElementSelection.java
[Elements.java]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/elements/Elements.java

The various element APIs are found in the [`elements` package][elements]. Ultimately, these are what tie darcy to some implementation. In order to get elements, however, there also needs to be an ElementContext implementation, and that context must support at least one Locator.

[elements]: https://github.com/darcy-framework/darcy-ui/blob/master/src/main/java/com/redhat/darcy/ui/elements/