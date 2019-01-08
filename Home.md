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


getOptions() is used to get the selected option from the drop-down list.


The problem of same origin policy disallows to access the DOM of a document from an origin that is different from the origin we are trying to access the document.

assert and verify if the given condition is true or false but assert will halt the execution as well

XPath is used to locate a web element based on its XML path. XML stands for Extensible Markup Language and is used to store, organize and transport arbitrary data.



The framework is a constructive blend of various guidelines, coding standards, concepts, processes, practices, project hierarchies, modularity, reporting mechanism, test data injections etc. to pillar automation testing.

Types of framework...keyword hybrid behaviour data driven

Implicit wait and explicit wait


The “Same Origin Policy” is introduced for security reason, and it ensures that content of your site will never be accessible by a script from another site.  As per the policy, any code loaded within the browser can only operate within that website’s domain.

To avoid “Same Origin Policy” proxy injection method is used, in proxy injection mode the Selenium Server acts as a client configured HTTP proxy , which sits between the browser and application under test and then masks the AUT under a fictional URL


The desired capability is a series of key/value pairs that stores the browser properties like browser name, browser version, the path of the browser driver in the system, etc. to determine the behavior of the browser at run time.

For Selenium,

It can be used to configure the driver instance of Selenium WebDriver.
When you want to run the test cases on a different browser with different operating systems and versions.

// WebDriver driver=new FirefoxDriver();
		// driver.manage().timeouts().implicitlyWait(30,TimeUnit.SECONDS);
		// driver.get("www.google.com");

		System.setProperty("webdriver.chrome.driver",
				"F:/Selenium/workspace/Sample Projects/libs/chromedriver.exe");
		WebDriver driver = new ChromeDriver();
		driver.get("https://www.facebook.com/");
		// driver.navigate().to(Url);
		// driver.navigate().back();
		// driver.navigate().forward();
		// driver.navigate().refresh();
		// driver.manage().deleteAllCookies();

		driver.manage().window().maximize();
		
		driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);

		driver.findElement(By.id("email")).sendKeys(
				"aksr30587@gmail.com" + Keys.TAB);
		driver.findElement(By.id("pass")).sendKeys();
		
		driver.findElement(By.xpath("//*[@id=\"u_0_d\"]")).click();
		driver.findElement(By.name("websubmit")).click();

		WebDriverWait wait = new WebDriverWait(driver, 10);
		wait.until(ExpectedConditions.elementToBeClickable(By.name("locator")));

//		File scrnsht = ((TakesScreenshot) driver)
//				.getScreenshotAs(OutputType.FILE);
//		FileUtils.copyFile(scrnsht, new File("e:\\google_page.png"));

		// String abc;
		// abc=driver.findElement("")

		// Select a value from a dropdown buttton
		// WebElement
		// monthElement=driver.findElement(By.name("birthday_month"));
		// Select dropdown=new Select(monthElement);
		// dropdown.selectByVisibleText("Jun");
		// System.out.println(monthElement.getText());
		// List<String> options=dropdown.getOptions();

		// performing mouseover and dragdrop operations
		// WebElement loginButton=driver.findElement(By.id("loginbutton"));
		// Actions action=new Actions(driver);
		// action.moveToElement(loginButton).perform();
		// action.click(loginButton);

		// WebElement element = driver.findElement(By.name("source"));
		// WebElement target = driver.findElement(By.name("target"));
		// (new Actions(driver)).dragAndDrop(element, target).perform();

		// Keyboard Keyboard=((HasInputDevices)driver).getKeyboard();
		// Keyboard.pressKey(Keys.F5);
		// Keyboard.sendKeys(Keys.chord(Keys.CONTROL,Keys.SHIFT,"o"));

		// javascript alert

		// Alert alert = driver.switchTo().alert();
		// String message = alert.getText();
		// alert.accept();
		// alert.dismiss();

		// List allLinks= driver.findElements(By.xpath("//a"));
		// //display the count of links in the page
		// System.out.println(allLinks.size());
		// //display the text for each link on the page
		// for(int i=0;i
		// {
		// //display href for each link
		// System.out.println(allLinks.get(i).getAttribute("href"));
		// //display text for each link
		// System.out.println(allLinks.get(i).getText());
		// //perform click action
		// allLinks.get(i).click();
		//
		// }

		// WebElement parentMenu =
		// driver.findElement(By.linkText("Tourist Trains"));
		//
		// Actions act = new Actions(driver); //Create Action object for Driver
		//
		// act.contextClick(parentMenu).build().perform(); //Context Click
		//
		// act.sendKeys(Keys.ARROW_RIGHT).build().perform();
		// Thread.sleep(1000);
		// act.sendKeys(Keys.ARROW_DOWN).build().perform();
		// Thread.sleep(1000);
		// act.sendKeys(Keys.ENTER).build().perform();
		//

		// Set windowHandles = driver.getWindowHandles();
		// Iterator it = windowHandles.iterator();
		//
		// String parentBrowser= it.next();
		// String childBrowser = it.next();
		// driver.switchTo().window(childBrowser);
		// Thread.sleep(3000);
		//
		// driver.close(); //close the current window(Child Browser)
		// driver.switchTo().window(parentBrowser); //Switch to Parent Browser

		// driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);
		//
		// List frms= driver.findElements(By.tagName("iframe"));
		// System.out.println(frms.size());
		// driver.switchTo().frame(0);
		// driver.findElement(By.id("clicktripad")).click();

		//
		// driver.close();
		// driver.quit();


driver.findElement(By.xpath(“xpath of textbox ”)).getSize().getWidth();
driver.findElement(By.xpath(“xpath of textbox ”)).getSize().getHeight();

WebDriver driver = new FireFoxDriver();
if (driver instanceof JavascriptExecutor) {
((JavascriptExecutor)driver).executeScript("{JavaScript Code}");
}

