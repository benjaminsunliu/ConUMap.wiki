# Architecture Overview for ConUMap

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

## Diagrams

### Domain Model

![Domain Model Diagram](./assets/software-architecture/DomainModel.png)

The catalogs blocks found in the domain model are a way to represent a faster indexing method where the system can search the related catalog directly from the Map instead of needing to go through the various layers of nesting.
### Component Diagram

![Component Diagram](./assets/software-architecture/Component%20Diagram.png)

### Class Diagram

![Class Diagram](./assets/software-architecture/ClassDiagram.drawio.png)

As can be seen in the class diagram,the Transportation interface shows an example of abstraction and polymorphism that allows various different transport types while allowing the sharing of common behaviour. Components like the LoginManager and TransportManager serve the role of coordinators for application state. Most state updates between components are handled through React's state management and hooks, which follows  similar principles to the Observer pattern by allowing components to respond automatically to changes in application state.

## Our Design Patterns

### Behavioral 


**[Observer](https://refactoring.guru/design-patterns/observer)**:
Observer patterns are prevalent in various areas of the code since it is built in to react with hooks like useState which encapsulates the same beahviour. This can be found in almost all components in the project.



**[Strategy](https://refactoring.guru/design-patterns/strategy)**: The various different transportation methods each compose a unique strategy. With the Strategy pattern, we are able to switch out different strategies at runtime for showing routes.
The example can be found in the following [PR](https://github.com/benjaminsunliu/ConUMap/pull/101/changes#diff-41d1e2e3dc31aa1ec4eeb42f492f9843ea7781c3d2ce2260a9ebcb9f8632a63dR10).


### Creational

**[Singleton](https://refactoring.guru/design-patterns/singleton)**: The Singleton patterns lets us ensure that there is only a single instance of a class. This works slightly differently in javascript/typescript where the module system lets us create singleton without needing the traditional OOP methodology. The ES6 modules use a cache which means that subsequent imports won't return different data or functions. An example of this can be found in `map.ts` where the constant `CAMPUS_BUILDING` behaves as a. The code can be found in this [PR](https://github.com/benjaminsunliu/ConUMap/pull/100/changes#diff-7628e13ae7d12116760e5cf33696d79d4e864b8b0cf3c43f9ac1ce35a051cb4dR64).

For a more traditional example there is the AuthenticationStore class which is an implementation of the classic Singleton Pattern. The code can be found on this [PR](https://github.com/benjaminsunliu/ConUMap/pull/126/changes#diff-48946ea1e28c0e46086f4b5dbff98079b6f4dd69d82cb06da3c7eddc065813c6R6) and is pictured below.
![Singleton Example](assets/software-architecture/singleton-example.png)

### Structural

**[Composite](https://refactoring.guru/design-patterns/composite)**: The entiriry of React is an example of the Composite pattern since it uses hierarchical structure to manage the nesting of components. An exampleof this is the `map-viewer.ts` file which contains many UI components nested within each other as can be seen in this [PR](https://github.com/benjaminsunliu/ConUMap/blob/master/components/map/map-viewer.tsx).

**[Facade](https://refactoring.guru/design-patterns/facade)**: We use the Facade design patern to obfuscates some more complex logic. For example, it was used in `fetchDirections()` which is a utils functions that returns the direction from Google depending on the transport method. it hides the HTTP request setup, the API response parsing and validation, the timeout management with AbortController and error handling and logging. The link to the PR can be found [here](https://github.com/benjaminsunliu/ConUMap/pull/124/changes#diff-e7b161ea7e27ad89691b7add8686d83a5d9006d6cc3231ca2550aff9ef50a0fbR288).

Another example is in the Calendar component where the login module serves as the interface while AuthContextProvider and AuthenticationStore are the different strategies. The code can be found [here](https://github.com/benjaminsunliu/ConUMap/pull/126/changes#diff-b77a1417c9044688a9b8aa1726737369564cf4c81e407997c1d9e8042375d39bR7)

![Facade Example](assets/software-architecture/facade-example.png)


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
Pros:
1. Default and bundled with Expo
2. Most popular with react native
3. Custom markers on map
Cons:
1. Doesn't allow for offline maps navitation

##### [mapbox](https://github.com/rnmapbox/maps?tab=readme-ov-file)
Pros:

1. Technically allows for offline map support
Cons:

1. [Pricing](https://www.mapbox.com/pricing) above 1000 requests a month
2. The react native part of the library isn't maintained by the company
3. The offline map support doesn't have good documentation

#### [react-native-geolocation-service](https://github.com/Agontuk/react-native-geolocation-service): 
More accurate than the default RN location API; essential for pinpointing which campus the student is currently on.
It interfaces with the Fused Location Provider on Android and CoreLocation on iOS. It is the most reliable way to get a user’s coordinates. Seems crucial for the shuttle feature because it tells the app exactly how far the student is from the bus stop.

Pros:
1. Offers High-fidelity Polling, giving you very accurate latitude and longitude data.
2. Includes a Distance Filter, so the app only re-calculates the route when the student has moved a certain number of meters.
3. Better Permission Lifecycle handling than the default React Native location tool.

Cons:
1. Significant battery usage when set to the highest accuracy mode.
2. Can have a slow Time to First Fix, meaning the "blue dot" might take a few seconds to appear.
3. Requires strict Privacy Policy disclosures for the App Store and Play Store.

#### [The rest](https://dev.to/erenelagz/best-react-native-map-modules-comparison-of-the-most-popular-8-libraries-201b)

Either unpopular, unmaintained, or is not great for maps in North America.

### Accessibility  	
#### [RN Gesture Handler ](https://docs.swmansion.com/react-native-gesture-handler/)
Provides "declarative" touch logic, making it easier to create large, forgiving tap targets.
Standard React Native touch handling can be a bit slow because it has to communicate back and forth with the js/ts code. This library moves that logic to the Native side. It lets you define Hit Slops (making the clickable area bigger than the actual button) to help students with physical impairments hit their targets.

Pros:
1. Operates on the Native thread, ensuring that touch responses feel "snappy" even when the app is loading a map.
2. Allows for Simultaneous Recognition, meaning a student can pan the map and zoom at the same time without the UI locking up.
3. Uses State-based logic, making it easy to program different behaviors for a "Long Press" versus a "Force Touch."

Cons:
1. Setup is a bit complex because it requires Native Linking in the Android and iOS project files.
2. Can interfere with the Navigation Stack if you don't configure the gesture "bubbles" correctly.
3. Harder to simulate and test in a web-based emulator.

#### [React Native TTS](https://github.com/ak1394/react-native-tts)
Converts navigation text into spoken turn-by-turn directions.
The library goes into the phone’s Native Speech Synthesis API & turns text strings into spoken audio. For students who struggle with literacy, this acts as an Accessibility Layer that interprets the screen data and reads it out through the device.

Pros:
1. Utilizes Native Engine Integration, meaning it doesn't need the cloud and works with zero latency.
2. Supports Audio Session Management, which allows for ducking (eg. lowering the volume of other apps like Spotify) during navigation.
3. Offers granularity in speech control, letting you adjust the pitch, rate, and voice quality.

Cons:
1. Voice availability is device-dependent, so a budget Android might sound different than a new iPhone.
2. Requires Lifecycle Management to make sure the app doesn't keep talking after the student closes the screen.

#### [React Native Voice](https://github.com/react-native-voice/voice) 
Enables voice-to-text building selection (eg. "take me to Hall Building").
This is a wrapper for Automatic Speech Recognition (ASR). It lets students talk to the app instead of typing. It converts voice waves into text data that the app can use to search for buildings or shuttle times. Useful for input accessibility, especially for users with motor impairments.

Pros:
1. Provides Real-time Transcription, so the user sees partial results immediately while they speak.
2. Supports Event-driven programming, letting the app trigger actions automatically as soon as it recognizes a keyword.
3. Uses On-device Recognition when available, which is better for privacy and speed.

Cons:
1. Very sensitive to ambient noise, which can cause a high Word Error Rate (WER) on a busy campus.
2. Requires manifest permissions (eg. mic access), which can be a privacy block for some users.

#### [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/)
Includes useReducedMotion to automatically disable animations if the user's system settings require it.
Reanimated uses something called worklets to run animations separately, which is a lifesaver for students with epilepsy because it ensures movement is consistent and never "stutters" or flashes.

Pros:
- Offloads execution to the UI thread, which prevents frame drops and such that can trigger sensory issues.
- Supports declarative animations, making it easier to maintain a reduceMotion state across the whole app.
- Uses synchronous updates, so the UI stays perfectly in sync with user touches.

Cons:
- The Worklet syntax is tricky and has a steep learning curve
- Debugging can be a pain because the code runs in a different JavaScript runtime than the rest of the app.

#### [react-native-maps](https://github.com/react-native-maps/react-native-maps): 
The primary library for Google Maps integration. It supports Polylines (drawing the walking route) and Markers (building photos for landmarks).
The library provides the MapView component, which acts as a window into Google Maps. We'll use Polylines to draw the route between SGW and Loyola. You can also use custom overlays to highlight building footprints, which helps neurodivergent users understand the physical boundaries of the campus.

Pros:
1. Supports Native Rendering, so zooming and panning are handled by the phone's GPU.
2. Allows for Marker Clustering, which keeps the map clean by grouping icons together until you zoom in.
3. Easily handles GeoJSON data (if needed), making it simple to import campus-specific map layers.

Cons:
1. Rendering too many layers can cause the phone to heat up and/or lag.
2. Google *might charge fees* if the app hits a very high number of map loads.
3. Styling the map (like using "Dark Mode") requires a JSON style object that can be annoying to maintain.


