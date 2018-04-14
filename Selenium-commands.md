### Back
Navigates browser to a previous page (if any) 

### CaptureEntirePageScreenshot _path_
Takes a screenshot of the current page and writes it to a given path

### Clear _locator_
Clears a value of located element(s)  

### Click _locator_
Performs a mouse click on located element(s)  

### ClickAt _locator_, _offset_
Performs a mouse click on located element(s) with a given offset  

### Count _locator_
Returns number of located elements  

### Deselect _locator_, _optionLocator_
Deselects option for a located element  
Option may be located using index, label, or value  
E.g. index=0

### DoubleClick _locator_ 
Performs a double mouse click on located element(s)  

### Close
Closes current browser instance  

### DeleteAllCookies
Deletes all cookies from the current browser instance  

### DeleteCookieNamed _name_
Deletes all cookies that have a given name  

### Execute _javascript_
Executes a javascript in the current browser instance  

### Focus _locator_
Moves focus on located element  

### Forward
Navigates browser back to a next page (if any) 

### GetAttribute _locator_, _attributeName_
Returns a located element's attribute value

### GetCookies
Returns all cookies of the current browser instance  

### GetCookieNamed _name_
Returns detail for a cookie with a given name  

### GetCssValue _locator_, _propertyName_
Returns a located element's css property value

### GetCurrentUrl
Returns the current page's url 

### GetElementHeight _locator_
Returns a located element's height in pixels

### GetElementSource _locator_
Returns a located element's source code

### GetElementWidth _locator_
Returns a located element's width in pixels

### GetPageSource
Returns the current page's source code  

### GetTagName _locator_
Returns a located element's tag name

### GetText _locator_
Returns a text value of located element  

### GetTitle
Returns the current page's title 

### Highlight _locator_
Changes a located element's background color to yellow  

### IsDisplayed _locator_
Returns an indication whether the located element is visible  

### MouseDown _locator_
Pushes mouse button down on a located element  

### MouseDownAt _locator_, _offset_
Pushes mouse button down on a located element with a given offset  

### MouseUp _locator_
Releases mouse button down on a located element  

### MouseUpAt _locator_, _offset_
Releases mouse button down on a located element with a given offset  

### Open _url_
Navigates to a given url  

### Pause _ms_
Freezes processing for a given number of milliseconds  

### Refresh
Refreshes the current page  

### SavePageSource _path_
Saves the current page's source code to a file

### Select _locator_, _optionLocator_
Selects option for a located element  
Option may be located using index, label, or value  
E.g. index=0    

### SetBrowser _browser_
Sets browser type

### SetImplicitWait _timeoutInMs_
Sets a maximum amount of time the driver tries to locate an element before throwing an exception

### SetPageLoadTimeout _timeoutInMs_
Sets a maximum amount of time the driver waits for a page to load

### SetZoom _zoomLevel_
Sets zoom level  

### Submit _locator_
Submit a located element that is a form

### Type _locator_, _value_
Sets a located element's value  

### TypeKeys _locator_, _keys_
Simulates keyboard presses on a located element  

### TypeKeysLikeHuman _locator_, _keys_
Simulates keyboard presses on a located element, random delays between each key press are generated

### VerifyText _locator_, _pattern_
Throws an exception if a located element's text does not match a given pattern  

### WaitForCondition _javascript_, _timeout_
Waits for a given number of milliseconds or while a javascript script returns false  

### WindowFocus
Focuses a current browser window  

### WindowMaximize
Maximizes a current browser window   