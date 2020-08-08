EternalUI DSL is based on some Entities:
### View
A view defines a url in your application. It should be a Class that Extends EternalUI

### Page 
A page is the definition of the interface for your view. It is given to EternalUI constructor and EternalUI class will build the UI based on the page definition. A page will always extends: Page<PageDomain> from the EternalUI framework. The Page<PageDomain> constructor needs a UIComponent (definition of the web page with EternalUI DSL) and a PageDomain for the base features. 

### PageDomain
Is a container of a bean class that will be the Bean that will store all the values written on the page from the client. 

## Sample Login View
We want to define a simple Web Login form:

![LoginScreenshot](https://photos.app.goo.gl/6ccYHsDj8SjajQc1A)