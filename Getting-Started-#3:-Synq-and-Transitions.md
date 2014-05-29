When you are using an application, you are reactive. You wait for feedback from the UI before proceeding at nearly every step of the way. You don't go clicking around on buttons that aren't there. You wait until you can see them. You have patience.

Computers don't yet have this luxury. And so, automating interaction with an application necessarily involves constantly syncing up that automation code with the application code. The computer is blindfolded. You can't just tell it where to click, you have to give it a means to _see_ into the application, to solicit feedback, just as you would do implicitly.

Darcy leverages another library for this duty: [synq][1]. In this tutorial we'll learn the basics of Synq's API and how it cooperates with darcy.

[1]: https://github.com/darcy-framework/synq

## Owning behavior in views
When you type in a search query and press 'enter' in Google, an asynchronous request is made to retrieve your search results. If we tried to examine or interact with the results too soon, our automation code might find there were no results to interact with, or worse, fail if it assumed there was at least one! It is not the responsibility of everything interacting with that page to know about this caveat, and how to deal with it. Clearly, it is the most maintainable thing to own this in the page object that would represent the Google search page. Let's see what that might look like.

```java
import static com.redhat.synq.Synq.after;

public class GoogleSearch extends AbstractView {
  @Require
  private final TextInput query = textInput(By.id("gbqfq"));

  public void searchFor(String queryToSearch) {
    query.clearAndType(queryToSearch);

    after(() -> query.sendKeys('\n'))
      .expect(() -> !getSearchResults().isEmpty())
      .waitUpTo(30, TimeUnit.SECONDS);
  }

  public List<SearchResult> getSearchResults() {
    // Get a new list each call to make sure our results are current
    // This uses a custom element implementation... we'll talk about how that works later
    return getContext().element()
        .listOfType(SearchResult.class, By.xpath("//li[@class]"), SearchResultImpl::new);
  }
}
```

So, if you're not familiar with Java 8's lambda expressions, [now's the time to review][2]. What we're doing here should be pretty readable: after we press enter on the query text box, we should expect at least one search result to be displayed, and we want to wait up to 30 seconds for that expectation to be met. Behind the scenes, the enter key is not pressed until we tell synq to wait.

The synq API is very flexible and you should take full advantage of it to make your automation more reliable and failures more identifiable. Read more about synq's API [here][1].

## Transitions
One of the most helpful patterns with page objects, and therefore darcy, is returning other page objects in their methods. If you expect your login page to take you to an account overview page after a succesful login, then you should have a ```loginExpectingSuccess``` method that returns an ```AccountOverview``` page object.

[2]: http://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html