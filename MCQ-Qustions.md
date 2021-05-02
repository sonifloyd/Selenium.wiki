1. * # Welcome to the Selenium wiki!
Q1:# ## Name the class to customize the Chrome browser.
### DesiredCapabilities
Q2:How to handle SSL certificates in Chrome browser in Selenium?

DesiredCapabilities ch=DesiredCapabilities.chrome();
ch.setCapability(CapabilityType.ACCEPT_SSL_CERTS, true);

Q3:Identify the method to maximize the browser window.
driver.manage().wnindow().maximize();

Q4:How to delete cookies in Selenium Web Driver?
driver.manage().deleteAllCookies();
driver.manage().deleteCookieNamed("sessionKey");
Q5.How to capture screenshots with Selenium Web driver?
File src= ((TakesScreenshot)driver).getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(src,new File("C:\\Users\\ranad\\Documents\\Selenium\\Screenshort\\screenshot.png"));
					




