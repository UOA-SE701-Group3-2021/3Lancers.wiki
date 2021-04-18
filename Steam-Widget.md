# Documentation for using the Steamworks API for the widget

The widget will take a steam vanity name and use that to retrieve a list of owned games. 

1. [Generate a Steam Web API Key](https://steamcommunity.com/login/home/?goto=%2Fdev%2Fapikey)
2. Navigate to the backend and type in your steam key in the backend terminal. The data will be sent to steam.js telos-backend\src\routes\api\steam.js. 
Use the syntax shown in the screenshot below (Note: if you're using mac or linux, use ```export``` instead of ```set```)

![backend steam key](https://user-images.githubusercontent.com/61725957/115136295-01fd6900-a073-11eb-8237-64b61a7a136f.jpg)

3. Open the file steam.jsx located in ```frontend\src\components\steam\``` and add your steam username into line 7

4. Run the code with ```npm start``` on the frontend and backend 

- Note: This will only get owned games for the person who generated the API key, their friends, and public steam profiles