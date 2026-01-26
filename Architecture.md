# Architecture Choice for ConUMap

Most mobile applications use a [multi-layered approach](https://www.einfochips.com/blog/mobile-app-architecture-a-comprehensive-guide-for-2025/) to their software architecture. More coarsely defined as a "View", "Logic" and "Data" layers. Nevertheless, there are many versions of this multi-layered approach choosing the right one for our needs is dependent on our development needs and what is best for our application.

## Our needs

- Suited for React/React Native
- Communicating with 3rd party HTTP API'S
- Reading large amounts of information to a database
- Suited for small applications

### Popular architecture styles

The most popular three layered architectures are

- [model-view-viewmodel](https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm)
  - Recommended by [android](https://developer.android.com/topic/architecture/recommendations#lifecycle)
- [model-view-projection](https://learn.microsoft.com/en-us/archive/msdn-magazine/2006/august/design-patterns-model-view-presenter)
- [model-view-controller](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)

### What we should go for

We will also use the three layered approach (View, Logic, Data) for our mobile application and map it specifically to our needs. More specifically, we will inspire ourselves from the each style of the 3 layered approach and adapt it to our react needs using [this article](https://medium.com/@tusharkumar27864/learn-clean-code-architecture-for-react-native-projects-c0d2dd720dfe) and [this article](https://itnext.io/the-evolution-of-a-react-application-a28c14496473) as our main inspirations.

#### Structure

Our application will still be divided into 3 layers of view, logic and data but it will be done with the React specific concepts.

<div align="center">

```mermaid
block-beta
columns 1
  db(("User"))
  blockArrowId6<["&nbsp;&nbsp;"]>(down)
  block:Components
    A["Components"]
  end
  space
  block:Hooks
    H["Hooks"]
  end
  space
  block:Services
    S["Services"]
  end
  space
  Components --> Hooks
  Hooks --> Services
  style A fill:#3dda85,stroke:#333,stroke-width:4px,color:#000
  style H fill:#4282f2,stroke:#333,stroke-width:4px
  style S fill:#092f42,stroke:#333,stroke-width:4px
```

</div>

Our React components and screens will be the "View" layer of our architecture. They will hold nothing much besides state that is relevant to UI and they will use the next layer to get most of the domain specific logic and data that they need.

Custom react hooks will function as our "Logic" layer for more complicated domain logic that isn't relevant to the UI. Per our source article, we can see that we can extract even more heavy buisiness logic into [specific domain models](https://itnext.io/the-evolution-of-a-react-application-a28c14496473#d4af). We will apply this as needed within our project.

Service objects and data stores will serve as our "Data" layer. These objects and data stores will be communicating with the logic layer to connect our application to the outside world (via API'S) and have persistance (via data stores).

To visualise this layered architecture better, here is the folder structure that we will be using for our project that clearly separates each of the layers.

```
/client
  /datastore     # Data layer
  /services      # Data layer
  /hooks         # Logical Connectors between UI and data
  /components    # Reusable UI components
  /screens       # Screen components
  /utils         # Shared utilities
  /constants     # App constants
```

based on [this article](https://medium.com/@tusharkumar27864/learn-clean-code-architecture-for-react-native-projects-c0d2dd720dfe#d923)

## Our code considerations

We will follow some guidlines to help us develop this application faster and more flexible to changes

- [Clean code](https://gist.github.com/wojteklu/73c6914cc446146b8b533c0988cf8d29)
- [Result interface pattern](https://medium.com/@asher.garland/result-oriented-interface-pattern-explicit-error-returns-over-exceptions-2a64a7df1b94)

## Our Design Patterns

- [Singleton](https://refactoring.guru/design-patterns/singleton): For maintaing access to locally saved data.
- [Observer](https://refactoring.guru/design-patterns/observer): for our notification management

## Diagrams

### Domain Model

![Domain Model Diagram](./assets/software-architecture/DomainModel.png)

### Component Diagram

![Component Diagram](./assets/software-architecture/Component%20Diagram.png)

## Potential Libraries

- Storage:
  - [react-native-mmkv](https://github.com/mrousavy/react-native-mmkv?tab=readme-ov-file) great and fast
  - [react-native-storage](https://react-native-async-storage.github.io/3.0-next/) good but not fast
- Gestures:
  - [RN Gesture Handler ](https://docs.swmansion.com/react-native-gesture-handler/)
- Accesibility:
  - [React Native TTS](https://github.com/ak1394/react-native-tts)
  - [React Native Voice](https://github.com/react-native-voice/voice)
- Animations:
  - [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/)
- Geolocation Service:
  - [react-native-geolocation-service](https://github.com/Agontuk/react-native-geolocation-service)

### Maps

#### [react-native-maps](https://github.com/react-native-maps/react-native-maps)

###### Pros:

1. Default and bundled with Expo
2. Most popular with react native
3. Custom markers on map

###### Cons:

1. Doesn't allow for offline maps navitation

##### [mapbox](https://github.com/rnmapbox/maps?tab=readme-ov-file)

###### Pros:

1. Technically allows for offline map support

###### Cons:

1. [Pricing](https://www.mapbox.com/pricing) above 1000 requests a month
2. The react native part of the library isn't maintained by the company
3. The offline map support doesn't have good documentation

#### [The rest](https://dev.to/erenelagz/best-react-native-map-modules-comparison-of-the-most-popular-8-libraries-201b)

Either unpopular, unmaintained, or is not great for maps in North America.
