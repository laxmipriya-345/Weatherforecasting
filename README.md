Weather Application (Android)
An Android weather application built with Kotlin that retrieves
current weather information for a city using the OpenWeatherMap API.
Users enter a city name, tap Get Weather, and view the city name,
temperature in Celsius, and weather description.
Features
- Search current weather by city name.
- Display the city name, temperature (°C), and weather condition.
- Retrieve weather data from OpenWeatherMap.
- Perform API requests asynchronously so the interface remains
  responsive.
- Validate empty city-name input and display basic error messages.
Technology Stack
- Language: Kotlin
- Platform: Android
- Networking: Retrofit 2
- HTTP client/logging: OkHttp
- JSON parsing: Gson converter
- UI: Android XML layouts with View Binding
- Weather data: OpenWeatherMap Current Weather API
Project Structure
MYdemoapplication/
└── app/
    └── src/
        └── main/
            ├── java/com/example/mydemoapplication/
            │   ├── MainActivity.kt
            │   ├── WeatherApi.kt
            │   └── WeatherResponse.kt
            ├── res/
            │   └── layout/
            │       └── activity_main.xml
            └── AndroidManifest.xml
How It Works
1. The user enters a city name in the input field.
2. The app checks that the input is not empty.
3. Retrofit sends a request to the OpenWeatherMap current-weather
   endpoint.
4. Gson converts the JSON response into Kotlin data classes.
5. The app displays the city name, temperature in Celsius, and weather
   description.
6. If the city cannot be found or the request fails, the app displays
   an error message.
Requirements
- Android Studio
- Android SDK (the project is configured with compile SDK 34 and
  minimum SDK 24)
- Internet connection
- An OpenWeatherMap API key
Setup and Run
1. Clone or download this repository and open the MYdemoapplication
   folder in Android Studio.
2. Allow Gradle to sync and install the required dependencies.
3. Create an API key from
   OpenWeatherMap.
4. Configure the API key securely. The current project source contains
   an API key directly in MainActivity.kt; replace that exposed key
   and avoid committing secrets to version control. Prefer loading the
   key from an untracked local configuration file or another secure
   configuration mechanism.
5. Ensure the INTERNET permission is present in
   app/src/main/AndroidManifest.xml.
6. Run the app on an Android emulator or a physical Android device with
   internet access.
7. Enter a city name and tap Get Weather.
API
The app calls the OpenWeatherMap Current Weather endpoint:

https://api.openweathermap.org/data/2.5/weather

The request includes: - q: city name - appid: OpenWeatherMap API
key - units: metric (temperature in Celsius)

See the OpenWeatherMap API
documentation for details.
Current Scope and Limitations
- Weather lookup is based on a city name entered by the user.
- The current interface displays basic current-weather details only.
- Although location permissions are declared in the manifest, the
  current implementation does not retrieve the device's location.
- Forecasts, weather icons, saved cities, and automatic location-based
  weather are not implemented in the current code.
License
Laxmipriya Rout
