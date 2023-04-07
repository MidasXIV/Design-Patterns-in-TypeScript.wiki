<p>
  <h1 align="center">Repository Pattern</h1>
</p>

> The Repository Pattern is a design pattern that involves creating an abstraction layer between the **data access logic** and the rest of the application. The **Repository class** is responsible for managing the data access logic, and it shields the rest of the application from the implementation details of how data is retrieved and stored. The Repository Pattern is an encapsulation of these **classes**. Implementing a Repository Pattern helps to keep controllers (or other components) focused on a single responsibility by abstracting away the data access logic, which can often be complex and error-prone. By separating the concerns of data access and business logic, the application can be more modular, testable, and maintainable.

##### Repository pattern are often described as modification of a Façade pattern, this is because similar to a façade pattern implementation the repositories created using the repository patterns return an object that provide a simplified interface to a larger body of code, which in our case is to perform complex data access logic ( such as perform validation on incoming data to be stored in database, create if entry doesn't exist etc. ) and also retrieval of database objects.

***

> Before we get to common controller implementations lets discuss common Jargons I encountered while trying to understand the pattern myself;
>   * What exactly is a **Controller** ? We can think of a Controller as a piece of code that executes when we reach an API endpoint; for example it is the function that executes when we make a GET request to a `https://our-api.com/domainObject/{id}` to fetch a domainObject (could be your Product, User etc. ) by Id.
>
>  * What do you mean a **Repository** ? We can think of Repository as an encapsulation of functions which handle the fetching and persisting of our DomainObjects. A repository is a class which handles all of CRUD (Create, Read, Update, Delete) responsibilities and also validation often referred as persistence.

> It's worth noting that the responsibilities of a controller and repository may vary depending on the specific architecture and design of the application, but in general, the controller handles the flow of data between the user and the application, while the repository handles the data access logic.

***

### The easiest way to understand the intent of the Adapter pattern is to look at how controllers are generally written.

For this example we'll take a look at one of my old projects and try refactoring our controller. ([here](https://github.com/MidasXIV/anavrin/blob/dea4d27ae7d83b066e982ec84380e5f82647fb01/src/controllers/dividendController.ts) you can take a look at the controller before the refactoring )

> In brief the controller scrapes Yahoo finance and fetches dividend information for a given ticker. 

Here is a general overview of how the controller initially looks.

```typescript
export default class DividendController {
  nameQuerySelector = "h1.D\\(ib\\)";

  quoteQuerySelector = ".Fz\\(36px\\)";

  exchangeQuerySelector = ".Mt\\(-5px\\) > div:nth-child(2) > span:nth-child(1)";

  dividendCurrencyQuerySelector = "div.Mt\\(20px\\) > span:nth-child(1) > span:nth-child(1)";

  dividendHistoryTableQuerySelector = "table tbody";

  stockSummaryQuerySelector = "table.M\\(0\\):nth-child(1) tbody";


  private static getYahooFinanceDividendHistoryURL(ticker: string): string {}

  private static getYahooFinancedividendProfileURL(ticker: string): string {}

  private static makeRequest(url: string): Promise<string> {}


  private parseStockName($: cheerio.Selector): string {}

  private parseExchangeName($: cheerio.Selector): string {}

  private parseStockPrice($: cheerio.Selector): number {}

  private parseStockCurrency($: cheerio.Selector): string {}

  private parseStockSummary($: cheerio.Selector): StockSummaryInterface {}

  private parseDividendHistory($: cheerio.Selector): Array<DividendInformationItemInterface> { }

  private static getAnnualDividends(DividendHistory: Array<DividendInformationItemInterface>,dividendAmount: number): AnnualDividendInterface {}

  private static getAnnualDividendGrowth(AnnualDividends: AnnualDividendInterface): AnnualDividendGrowthInterface {}


  public getDividendInfo(request: NextApiRequest, response: NextApiResponse): Promise<void> {}

  public getDividendHistory(request: NextApiRequest, response: NextApiResponse): Promise<void> {}
}
```

### STEP 1

#### First we examine our **controller(s)** and see the responsibilities it has, make note of responsibilities like *fetching data from database*, *massaging retrieved data info to desired response*, *validating the request objects made to the endpoint*.

Notes from analyzing the above controller
* As we can see the `DividendController` class has two public functions these are our API route handlers, so first our controller handles logic for 2 API endpoints.
* Although the implementations are hidden we can tell that the `DividendController` class is responsible for handling the API request **and** fetching the appropriate YahooFinance page **and** parsing the page.
* Since it is a controller it is responsible for validating the request and ensuring the data returned adheres to some interface.
* Every time we need to test our API endpoint we will fetch a page of YahooFinance.
* There really is no decoupling between the Dividend Information provider and the Controller itself, if We had to switch from Yahoo Finance to some other provider we would have to mess with the entire class.

### STEP 2

#### Identify the **domainObject(s)** that the controller requires.
The domain Object(s) in this case is the "ticker" or symbol whose dividend we're fetching and the "dividend" Object itself;

***

### Steps to implementing the Repository pattern. 

> **AGENDA** : The intent of the Repository pattern is to move the responsibility of how to interact with our database domainObject from our controllers to our repositories; To centralize/encapsulate our common data access functionality. 

1. First we examine our **controller(s)** and see the responsibilities it has, make note of responsibilities like *fetching data from database*, *massaging retrieved data info to desired response*, *validating the request objects made to the endpoint*.

2. Then identify the **domainObject(s)** that the controller requires. This will include User, Products etc. which are stored in your database.

3. **Design an interface(s)** for your **Repository** this should define expected behavior of our repositories (Designing an interface is inline with the Liskov's Substitution Principle). This will mainly define CRUD methods. Note each domainObject should have it's own Repository (Single responsibility principle).

4. Create a **concrete** class(es) that implement the interface described in the step above. This will be our repository, as you can see just by doing this we shield our controller from the implementation details of fetching / persisting data to our database.

5. The **Repository** class(es) are passed to our **controller**.

6. Refactor our **controller** class using the **repository(s)** passed to it.

***

<h3 align="center">When to use Repository pattern</h3>

<h5 align="center">
Repository pattern is great to separate our data access layer form our controllers, which belong to the Application Layer.
</h5>

* Minimizes duplicate query logic.
> The Repository pattern may be beneficial when your controller deals with multiple domain entities or when multiple controllers access the same domain entities and lot of the data access code is repeated. An extra layer of abstraction in this case can help you to eliminate duplication of query logic.

* Promotes testability (mocking data will be much simpler and easier) / You can use Dependency Injection.
> The interface you create for your repository can be passed as an expected input to your Controller. Then you can make a fake-repository object (with in memory mock data ) which implements that interface. This eliminates the need to rely on a database for testing.

* It's worth noting that while the Repository Pattern is often associated with database access, it can also be used to abstract access to other services or external resources, such as web services or file systems. This can help make code more modular and easier to maintain, as well as promoting separation of concerns.

***


References

* https://khalilstemmler.com/articles/typescript-domain-driven-design/repository-dto-mapper/
* https://khalilstemmler.com/articles/tutorials/dependency-injection-inversion-explained/

Personal Use-case
> Here's a messy PR where I try to refactor an existing controller to use a Repository pattern and also has Jest for tests.
* https://github.com/MidasXIV/anavrin/pull/75
