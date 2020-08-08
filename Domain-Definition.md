EternalUI DSL is based on some Entities:
### View
A view defines a url in your application. It should be a Class that Extends EternalUI

### Page 
A page is the definition of the interface for your view. It is given to EternalUI constructor and EternalUI class will build the UI based on the page definition. A page will always extends: Page<PageDomain> from the EternalUI framework. The Page<PageDomain> constructor needs a UIComponent (definition of the web page with EternalUI DSL) and a PageDomain for the base features. 

### PageDomain
Is a container of a bean class that will be the Bean that will store all the values written on the page from the client. 

## Sample Login View
We want to define a simple Web Login form:
![LoginScreenshot](https://lh3.googleusercontent.com/ogpPnzbQRhhaWmUbwgrPH8S1U0gf-_E1_PWTGQoM98567f2DaCU4rmlxfabIdsT_0oMVToOsh4mOn-qrroPFfawCbkvvr1pXIhKnSwp9gtd5hiZAsWxNI1m13Fri1nASz64I_AqIogU=w2400)

Using E-UI (EternalUI) framework this is a combination of a UI structure, that can be designed as:
![Structure Design](https://lh3.googleusercontent.com/tmTD1zOh-SXmtVNnim4-BerjN1G8lchfqqiFsI7_TJ52CXMLpVgPV8cTX2vimfUXcJLCGglcWA2q_57HX9kkuVC9VdwLlZXpjIlDay5PCPTZXB_PR7lj5LQnV65nGH-C8ZwN-E06wXA=w2400)

And then a function, that works on the Domain, that is a data class with username and password and use the Login informations.
E-UI will connect the UI to the domain class without any Vaadin Code, any change on the domain will be reflected on the UI and viceversa.

Code for this example: 
[Login Example Code](https://gist.github.com/marcomanzi/f639a646bc245dfe105e5f39539dcbc7)