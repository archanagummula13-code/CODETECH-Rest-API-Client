# Weather Information REST API Client

## Objective

The objective of this project is to develop a Java application that consumes a public REST API and displays fetched weather data in a clear, structured console format.

## Introduction

REST APIs are widely used to exchange data between applications over the internet. This project demonstrates how Java can be used to send HTTP GET requests, receive JSON responses, parse those responses, and present meaningful information to the user.

The application asks the user to enter a city name. It first uses the Open-Meteo Geocoding API to find the city's latitude and longitude. It then sends another request to the Open-Meteo Forecast API to fetch current weather details.

## Features

- Accepts city name from the user.
- Sends HTTP GET requests using Java `HttpClient`.
- Consumes public REST APIs.
- Parses JSON response without external libraries.
- Displays city, region, country, temperature, humidity, wind, and weather condition.
- Handles invalid city names, network errors, API failures, and JSON parsing errors.
- Uses object-oriented design with separate classes for API access, data modeling, parsing, and exceptions.

## Technologies Used

- Java
- Java HttpClient
- REST API
- JSON
- Open-Meteo Geocoding API
- Open-Meteo Forecast API
- Command Line Interface

## Software Requirements

- JDK 17 or later
- Command Prompt, PowerShell, Terminal, or any Java-supported IDE
- Internet connection

## Hardware Requirements

- Processor: Intel i3 or equivalent and above
- RAM: Minimum 4 GB
- Storage: Minimum 100 MB free space
- Network: Active internet connection

## Project Architecture

```text
Weather Information REST API Client
|
|-- Main.java
|   |-- Handles user input
|   |-- Displays formatted output
|
|-- WeatherApiClient.java
|   |-- Sends HTTP GET requests
|   |-- Calls geocoding and forecast APIs
|   |-- Converts API response into WeatherData object
|
|-- WeatherData.java
|   |-- Stores structured weather details
|
|-- SimpleJsonParser.java
|   |-- Parses JSON strings into Java Maps and Lists
|
|-- WeatherCodeMapper.java
|   |-- Converts weather condition codes into readable text
|
|-- ApiException.java
|   |-- Handles API-related application errors
|
|-- JsonParseException.java
    |-- Handles JSON parsing errors
```

## Working Procedure

1. The user runs the Java application.
2. The application asks the user to enter a city name.
3. The city name is passed to `WeatherApiClient`.
4. `WeatherApiClient` calls the Open-Meteo Geocoding API.
5. The geocoding response provides latitude and longitude.
6. The application calls the Open-Meteo Forecast API using those coordinates.
7. The JSON response is parsed by `SimpleJsonParser`.
8. Weather fields are stored in a `WeatherData` object.
9. The final weather report is displayed in a structured format.

## Code Explanation

### Main.java

This class contains the `main` method. It handles console input using `Scanner`, validates that the city name is not empty, calls the API client, and prints the weather report.

### WeatherApiClient.java

This class is responsible for REST API communication. It uses Java `HttpClient` to send HTTP GET requests. It contains methods for geocoding the city and fetching current weather data.

### WeatherData.java

This is a model class that stores the final weather information such as city, country, temperature, humidity, wind speed, and weather status.

### SimpleJsonParser.java

This class contains custom JSON parsing logic. It converts JSON objects into Java `Map` objects and JSON arrays into Java `List` objects.

### WeatherCodeMapper.java

The Open-Meteo API returns numeric weather codes. This class converts those numeric codes into readable weather descriptions.

### ApiException.java and JsonParseException.java

These custom exception classes improve error handling and make the code easier to maintain.

## Output Explanation

The output displays:

- City and region details
- Latitude and longitude
- Observation time
- Temperature
- Feels-like temperature
- Humidity
- Wind speed
- Wind direction
- Weather status

## Output Screenshots Section

Use the following sample console output in the project report:

```text
==============================================
      Weather Information REST API Client
==============================================
Enter city name: Delhi

--------------- Weather Report ---------------
City             : Delhi
Region/Country   : Delhi, India
Latitude         : 28.65195
Longitude        : 77.23149
Observation Time : 2026-06-08T16:15
Temperature      : 35.8 °C
Feels Like       : 38.7 °C
Humidity         : 42 %
Wind Speed       : 10.4 km/h
Wind Direction   : 270 °
Weather Status   : Mainly clear
------------------------------------------------
```

Error output example:

```text
==============================================
      Weather Information REST API Client
==============================================
Enter city name: unknowncityxyz
Unable to fetch weather details: No matching city found for "unknowncityxyz".
```

## Advantages

- Simple and easy to use.
- Does not require paid API access.
- Demonstrates real-world REST API consumption.
- Clean object-oriented design.
- Includes proper exception handling.
- Can be extended into a desktop, web, or mobile application.

## Future Enhancements

- Add five-day weather forecast.
- Add search history.
- Add support for multiple cities at once.
- Export weather reports to a file.
- Add GUI using JavaFX.
- Add unit tests with JUnit.
- Use a professional JSON library such as Jackson or Gson in larger projects.

## Conclusion

This project successfully demonstrates how to build a Java REST API client. It sends HTTP GET requests, consumes public weather APIs, parses JSON responses, handles exceptions, and displays useful weather information in a structured format. The project is suitable for internship-level submission and can be further improved with additional features.
