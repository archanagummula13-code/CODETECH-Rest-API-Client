# PPT Content: Weather Information REST API Client

## Slide 1: Title Slide

- Project Title: Weather Information REST API Client
- Internship Task: REST API Client
- Submitted To: CODTECH
- Technology: Java
- Developed By: Your Name

## Slide 2: Introduction

- REST APIs allow applications to communicate over the internet.
- Weather applications commonly use REST APIs to fetch live data.
- This project demonstrates how Java can consume a public REST API.
- The application fetches and displays current weather details for a user-entered city.

## Slide 3: Problem Statement

- Users need quick access to current weather information.
- Weather data is available through online REST APIs.
- The challenge is to send API requests, parse JSON data, and display useful results.
- The solution must be simple, structured, and reliable.

## Slide 4: Objective

- Build a Java console application.
- Accept city input from the user.
- Consume a public weather REST API.
- Parse JSON response data.
- Display weather details in a readable format.
- Apply exception handling and object-oriented programming principles.

## Slide 5: Technologies Used

- Java
- Java HttpClient
- REST API
- JSON
- Open-Meteo Geocoding API
- Open-Meteo Forecast API
- Command Line Interface

## Slide 6: System Architecture

- User enters city name.
- Main class sends city name to API client.
- API client fetches latitude and longitude using Geocoding API.
- API client fetches weather using Forecast API.
- JSON parser converts API response into Java objects.
- Weather data is displayed in structured console output.

## Slide 7: Implementation

- `Main.java`: Handles input and output.
- `WeatherApiClient.java`: Handles REST API calls.
- `SimpleJsonParser.java`: Parses JSON response.
- `WeatherData.java`: Stores weather details.
- `WeatherCodeMapper.java`: Converts weather codes into readable descriptions.
- Custom exceptions handle API and parsing errors.

## Slide 8: Output Screenshots

- Sample successful output:

```text
Enter city name: Hyderabad
Temperature      : 31.4 °C
Humidity         : 61 %
Wind Speed       : 12.6 km/h
Weather Status   : Partly cloudy
```

- Sample error output:

```text
Enter city name: unknowncityxyz
Unable to fetch weather details: No matching city found for "unknowncityxyz".
```

## Slide 9: Advantages

- Free public API with no API key required.
- Clean and modular Java code.
- Easy to compile and run.
- Demonstrates real-time API consumption.
- Includes proper error handling.
- Suitable for future extension.

## Slide 10: Conclusion & Future Scope

- The project successfully fetches live weather data using REST APIs.
- It demonstrates HTTP requests, JSON parsing, exception handling, and OOP.
- Future scope:
  - Add forecast for multiple days.
  - Add GUI using JavaFX.
  - Add search history.
  - Export reports.
  - Add automated tests.
