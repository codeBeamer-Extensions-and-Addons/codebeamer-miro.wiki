The plugin itself is at its core just a simple web application built with [React](https://react.dev), hosted on Github (on our [Github page](https://codebeamer-extensions-and-addons.github.io/codebeamer-miro/)). You can browse it like any other web app, but it won't do you much good.  
It's much more useful when embedded as a plugin on [Miro](https://miro.com). Thanks to their [Software Development Kit](https://developers.miro.com/docs/miro-web-sdk-introduction) (SDK), the app can communicate with Miro and ask it to do things like creating and modifying elements on a board.  

To get data about codebeamer Items, the app queries the codebeamer REST API via the Internet, using the authenticated user's credentials.

