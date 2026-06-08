# Weather Information REST API Client

## Project Overview

Weather Information REST API Client is a Java console application developed for the CODTECH internship task **REST API CLIENT**. The application accepts a city name from the user, calls a public REST API, parses the JSON response, and displays current weather information in a structured format.

The project uses the free Open-Meteo Geocoding API and Forecast API. No API key is required.

## Setup Instructions

1. Install JDK 17 or later.
2. Open a terminal in the project root folder.
3. Make sure the `src` folder is present.

## How to Compile

```bash
javac -d out src/com/codtech/weather/*.java
```

## How to Run

```bash
java -cp out com.codtech.weather.Main
```

## Sample Output

```text
==============================================
      Weather Information REST API Client
==============================================
Enter city name: Hyderabad

--------------- Weather Report ---------------
City             : Hyderabad
Region/Country   : Telangana, India
Latitude         : 17.38405
Longitude        : 78.45636
Observation Time : 2026-06-08T16:15
Temperature      : 31.4 °C
Feels Like       : 34.2 °C
Humidity         : 61 %
Wind Speed       : 12.6 km/h
Wind Direction   : 248 °
Weather Status   : Partly cloudy
------------------------------------------------
```

## Notes

- Internet access is required while running the program.
- Weather values are live API values, so output may vary by time and city.
- If the city is not found, the program displays a user-friendly error message.
