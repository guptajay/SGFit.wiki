## Product Perspective

Our product is a mobile application – a new self-contained product which aims to help the user improve their health by monitoring their food and water intake, among other functionalities. 

However, we access external government database API to get the weather data in Singapore as well as 2 other APIs - RakutenRapid API to get calorie and nutrition information and Google DialogFlow API to implement the Nutrition Expert chatbot. We refer to this information to calculate water/calorie intake and calibrate our chatbot’s responses. 

## Product Functions
The major functions that our application must perform are:
1. User Registration  
    * Age, Weight and Height input value check  
    * Update the user information into the user database (maintained as a text file) 
 
2. Water Intake   
    * Calculate Water intake target based on user information, entered workout details and weather  
    * Access Weather API  
    * Maintain water consumed thus far and display alongside target  
    * Display randomly generated tip from a database  
    * Maintain container size and provide functionality to user to change it when required  

3. Diet Tracker 
    * Take user input of food consumed  
    * Fetch information from API regarding how many calories contained in the user’s inputted food intake 

4. Nutritional Expert Chatbot  
    * Take user input and return queried information   
    * Fetch required data such as Vitamin information from Google DialogFlow API  

## User Classes & Characteristics
We anticipate that all kinds of users will use this product. In calculating the target water intake, they may be categorized according to:

* Age – It is scientifically proven that young children require disproportionately more water than regular adults. 
* Gender – It is found that on average, males require more water intake than females.
Weight – Water intake increases proportionally as a fraction of the user’s weight.
* Exercise – The amount of time and intensity of physical activity undertaken by users largely affects their target water intake.

Our app must provide adequate functionality to all such user classes via its simple interface and robust calculation algorithm.

## Operating Environment

This app has been built for both Android and iOS. The mobile operating systems with which is works are – Android Jelly Bean, v16, 4.1.x or newer, and iOS 13.4 or newer. Further, the mobile hardware compatibility is as follows – iOS devices (iPhone SE, iPhone 6S or newer) and ARM based Android devices.

In building this application, the following software dependencies required available from (https://pub.dev/) –

`flutter: sdk: flutter`  
`path_provider: ^0.4.1`  
`flutter_spinkit: ^4.1.2`  
`fluttertoast: ^3.1.3`  
`flutter_dialogflow: ^0.1.2`   
`simple_animations: ^1.3.3`    
`bubble: ^1.1.9+1`  
`cupertino_icons: ^0.1.2`  
`http: any`  
`flutter_icons: any`  
`shared_preferences: any`  

## Design & Implementation Constraints  
SGFit requires several APIs to function properly. Following are SGFits third party API dependencies –   
* Government Weather API (https://data.gov.sg/dataset/weather-forecast)  
* RakutanRapid API (https://english.api.rakuten.net/msilverman/api/nutritionix-nutrition-database)   
* Google’s DialogFlow API (https://dialogflow.com/)  

SGFit requires a mobile application written in Dart language on Google’s Flutter platform (along with auto-generated Ruby code from Dart language) that can be deployed either on iOS or Android platforms.

It also requires maintenance of the user information database. The application must adhere to the timing and speed performance guidelines stated by the non-functional requirements in this document.