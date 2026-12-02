# Cosmos

An interactive space-exploration website, built as a learning project with Spring Boot, Thymeleaf and Three.js.

## What's inside

- **Landing page**: animated starfield with a live HUD
- **Solar system console**: the 8 planets with real data
- **Planet pages**: real textured 3D planets (Saturn has rings) with text from NASA
- **Gravity Lab**: a real-time orbit simulator based on Newton's law of gravitation
- **Black Hole**: a GPU ray-traced Schwarzschild black hole (GLSL shader) with drag and zoom
- **Picture of the Day**: NASA's Astronomy Picture of the Day, fetched live
- **CERN Open Data**: browse real LHC datasets from CMS, ATLAS, ALICE and LHCb

## Tech

Java 21, Spring Boot 3.3, Thymeleaf, Three.js r160, plain HTML/CSS/JavaScript, Maven

## Run it

Open the project in IntelliJ IDEA and run `CosmosApplication`, or build the jar
(Maven: `clean`, then `package`) and run:

    java -jar target/cosmos-1.0.0.jar

Then open http://localhost:8080

No API key is needed. An internet connection is needed for NASA, CERN, fonts and Three.js.

## Credits

- Planet descriptions: NASA Science (science.nasa.gov)
- Picture of the Day: NASA APOD. Image rights belong to the credited owners.
- Planet textures: Solar System Scope (CC BY 4.0)
- Open data: CERN Open Data Portal (opendata.cern.ch). Neither CERN nor the experiments endorse works made with these data.
- Built step by step with AI assistance (Claude and ChatGPT). The black hole shader was generated with ChatGPT.