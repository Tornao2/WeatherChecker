# Weather Checker

A desktop weather application developed in Java using JavaFX. It retrieves weather information for a selected location and date range through external APIs.

## Features

- **Location Search** - Search for a location by name using a geocoding API and select the correct result from the returned locations.
- **Current Weather** - Display current temperature, apparent temperature, humidity, precipitation, atmospheric pressure, wind speed and weather conditions.
- **Hourly Forecast** - Browse weather data for individual hours within the selected date range.
- **Weather Details** - Select an hour to view additional information about its weather conditions.
- **Date Selection** - Choose the start and end dates for the requested weather data.
- **Weather Visualization** - Display weather condition icons and a graphical interface styled with CSS.

## Technologies

- Java
- JavaFX
- JSON-java
- Java HTTP Client
- CSS
- Open-Meteo API
- Geocoding API (geocode.maps.co)

## External APIs

The application uses two external services:

- [Open-Meteo API](https://open-meteo.com/en/docs) - Provides current weather conditions and hourly weather data.
- [Geocoding API](https://geocode.maps.co/) - Converts location names into geographic coordinates used to retrieve weather information.

Requests are sent over HTTPS, and JSON responses are processed to display the retrieved data.

## Configuration

To use the geocoding service, replace the `INSERTAPIKEY` placeholder in `Main.java` with a valid API key from geocode.maps.co.
