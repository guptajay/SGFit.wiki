## Software Interfaces

The application has the following software dependencies, indicated in the pubspec.yaml file:

`flutter: sdk`  
`path_provider`  
`flutter_spinkit`  
`fluttertoast`  
`flutter_dialogflow`  
`simple_animations`  
`bubble`  
`cupertino_icons`  
`http`  
`flutter_icons`  
`shared_preferences`  

The above dependencies need to be installed for the successful execution of the code.

The data storage has been done using local storage. This has been achieved by using path_provider which creates `txt` files on the local storage of the user and reads/updates this same txt file throughout.

Software interfaces include API calls (Weather Details, Nutrition Database and Chatbot) in the Water Tracker and the Diet Tracker. The use of global variables is done to update the water and diet intake. The Water Intake tracker uses the global variable `waterconsumed` and the Diet Tracker uses the global variable `caloriesConsumed`.
