Please use this page to determine which use case best applies to your particular security need.

## App-to-App (service-to-service) Interaction.
In this case, there is a need to call/interact with one service endpoint, from another, in a non-human way.

For example, the "caller program" could be:
*  a **Python program** calling a REST API,
*  a **Jupyter Notebook** making a service call,
*  a web application **backend service** layer, calling a REST API,
*  a **JavaScript API call** from a UI page,
*  etc..

**Service Area Implementation Requirements:**
* Must implement token refresh API calls in code
* Must implement endpoint call in program(s)

The below diagram shows the high-level use case:
<img width="980" alt="Screen Shot 2022-05-12 at 1 10 03 PM" src="https://user-images.githubusercontent.com/47542238/168159766-c38647d1-de53-4c93-87b4-78d371ccb888.png">


TODO:  cleanup above diagram


## Human-to-UI Interaction.
description coming soon..