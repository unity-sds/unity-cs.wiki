Please use this page to determine which use case best applies to your particular security need.
From this, you will be able to identify what technologies will be involved, and what adaptation code (if any) you will need to write.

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
<img width="942" alt="Screen Shot 2022-05-12 at 1 19 22 PM" src="https://user-images.githubusercontent.com/47542238/168161095-6539f61f-a8b0-423e-b9b0-9d1cf61f0352.png">





## Human-to-UI Interaction.
description coming soon..

## Reverse Proxy Interaction.
description coming soon..