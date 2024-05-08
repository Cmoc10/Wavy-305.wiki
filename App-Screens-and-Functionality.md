# Main functionality
## Pins
![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/Hazard-pins.jpg)
Our pins are made using the following thunkable blocks
![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/pins1.png)
This image shows the blocks that are responsible for adding hazard pins both to the map in the app as well as the backend by saving the latitude, longitude, title of the pin, and the image corresponding with the reported hazard
![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/pins2.png)
This image shows the blocks that are responsible for deleting both the pins in the app as well as the backend in firebase by comparing the latitude and longitude of the pin in the app to the latitude and longitude that is stored in the firebase to locate and delete the pin in the backend
![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/pins3.png)
This portion of the code shows how pins are initially loaded into the app upon opening by reading all the pins in firebase and creating them within the app
Elaborate on how these work **HERE**
## Chat Screen
![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/chat_screen.png)
This chat screen is made partially with the following blocks
![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/chat1.png)
Elaborate on how the chat screen works **HERE**
## Weather Screen
![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/weather_screenshot.png)

This weather screen was made with the following blocks

![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/weatherblocks1.png)

The app will get the lat and log of the beach stored in the Firebase database using its assigned beach id. Once it has the lat and lon, it will modify the weather api call to include the selected beach location.

![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/weatherblocks2.png)

We then call the Weather api and extract the required information, like the temp, wind, and weather condition like rain, clouds, fog, etc. We also use a custom cloud function to convert the given temperature from kelvin to fahrenheit.

![](https://github.com/Cmoc10/Wavy-305/blob/main/docs/weatherblocks3.png)

Then, we get to beach tide data by using another web api. The api will return a list of 4 tide events, 2 when the tide is low, and 2 when the tide is high. We parse that data into a list, and present it as a thunkable list.

