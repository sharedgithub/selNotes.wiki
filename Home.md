Selenium is a suite of tools for automated web testing.  It is composed of:

Selenium IDE (Integrated Development Environment). It is a tool for recording and playing back. It is a Firefox plugin.
 WebDriver and RC. It provides the APIs for a variety of languages like Java, .NET, PHP, etc. They work with most of the browsers.
Grid: you can distribute tests on multiple machines so that test can be run parallel which helps cutting down the time required for running test suites in the browser.

=> Types of webdriver api

AndroidDriver,
ChromeDriver,
EventFiringWebDriver,
FirefoxDriver,
HtmlUnitDriver,
InternetExplorerDriver,
iPhoneDriver,
iPhoneSimulatorDriver,
RemoteWebDriver

There are two types of wait in selenium
1) Implicit wait
2) Explicit wait

Implicit wait: driver.manage().timeouts().implicitlyWait(TimeUnit.SECONDS);

Explicit Wait

A) Thread.sleep();
B) Expected Conditons
     
     WebDriverWait ww=new WebDriverWait(driver,16);
     WebElement e=wait.until(ExpectedConditions.presenceOfElementLocated(driver.findElement(By.id("")));
                or ExpectedConditions.elementToBeClickable
      driver.manage().timeouts().pageLoadTimeout(500, SECONDS); // time to wait before throwing any error for pageload







The problem of same origin policy disallows to access the DOM of a document from an origin that is different from the origin we are trying to access the document.

difference between assert and verify

XPath is used to locate a web element based on its XML path. XML stands for Extensible Markup Language and is used to store, organize and transport arbitrary data.

The different drivers available in WebDriver are:

FirefoxDriver

InternetExplorerDriver

ChromeDriver

SafariDriver

OperaDriver

AndroidDriver

IPhoneDriver

HtmlUnitDriver

The following syntax can be used to launch Browser:

WebDriver driver = new FirefoxDriver();

WebDriver driver = new ChromeDriver();

WebDriver driver = new InternetExplorerDriver();

The framework is a constructive blend of various guidelines, coding standards, concepts, processes, practices, project hierarchies, modularity, reporting mechanism, test data injections etc. to pillar automation testing.

Types of framework...keyword hybrid behaviour data driven

Implicit wait and explicit wait


The “Same Origin Policy” is introduced for security reason, and it ensures that content of your site will never be accessible by a script from another site.  As per the policy, any code loaded within the browser can only operate within that website’s domain.

To avoid “Same Origin Policy” proxy injection method is used, in proxy injection mode the Selenium Server acts as a client configured HTTP proxy , which sits between the browser and application under test and then masks the AUT under a fictional URL