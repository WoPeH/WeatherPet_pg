# WeatherPet

A Java console app that prints the current weather and a 5-day forecast for Minsk, using the
[OpenWeatherMap](https://openweathermap.org/api) API.

It is a prototype: it also prints the raw JSON responses and a few debug lines.

## Requirements

- JDK 15 or later.
- The [org.json](https://github.com/stleary/JSON-java) library. The project was built with
  `org.json:org.json:chargebee-1.0`; the current `org.json:json` from Maven Central works too.
- An OpenWeatherMap API key (the free plan is enough).

## Running it

The app reads the API key from the `APIKey` environment variable.

```sh
javac -encoding UTF-8 -cp json-20250517.jar -d build src/com/company/*.java
APIKey=<your key> java -cp build:json-20250517.jar com.company.Main
```

On Windows, use `;` instead of `:` in the classpath.

## License

[MIT](LICENSE)
