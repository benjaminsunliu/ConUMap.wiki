### Accessibility:
To make our application accessible to all users, here are some issues/features to consider:

## FEATURES

# 1. Restricted mobility
- Step-free routing: Prioritize elevators, ramps, and curb cuts.
- Terrain data: Informs users of surfaces like gravel or steep slopes.
- Real-time updates: Alerts users to broken elevators or construction.

# 2. Motor/ Physical Impairments
- Large touch targets: All interactive elements must be a fairly large, minimum pixel size (eg. 44x44 pixels on iOs & 48x48 on Android, per guidelines). This gives physically-impaired users (and non-impaired users alike) more leeway when clicking a button, so they don’t have to be very precise per tap. 

- Gesture alternatives: Focus on simple taps instead of swipes or pinches. Avoid features that require shaking, tilting, or rotating the device, as these are often impossible for users with limited mobility or those using mounted devices. (Eg. to delete something, there should be a delete button - the user shouldn’t have to swipe the element-to-delete.)

- Switch Access support: Switch Access is “an accessibility feature that allows people with severe motor impairments to use a smartphone, tablet, or computer without touching the screen.” There are several things to consider, as a dev, regarding Switch control:
Focus Order: Switches move in the order you’ve laid out your code. If the "submit" button is technically the first thing in your code but appears at the bottom of the screen, the highlight will jump around randomly, which can confuse the user.
Grouping: If you have several small buttons in a grid, a switch user has to click many times to get past them. Instead, by "grouping" them in a container, they can skip the whole block with one click.
Invisible Elements: If a button doesn't have a text label (eg. a "plus" icon with no description), the Switch Access software won't know it's a button and might skip it entirely.

- Voice Control support: Provide clear content descriptions so Voice Control users can trigger actions by name.

- Flexible Timing: Allow users to extend or disable time limits for interactions/prompts, as motor impairments can increase the time needed to react to those.

*Note: For experimentation, you can install the following browser to simulate various disabilities or difficult conditions people may have: 
[Web Disability Simulator - Chrome Web Store](https://chromewebstore.google.com/detail/web-disability-simulator/olioanlbgbpmdlgjnnampnnlohigkjla?pli=1)

# 3. Illiteracy / Visual impairments   
Some key takeaways regarding developing & writing for users with lower levels of literacy are that they rely on visual cues, linear paths, and the information & intuition provided by icons rather than dense text.

- Color-coded, simple routing: Use consistent colors (e.g., "follow the green line for the shuttle") to guide navigation. 

- Emphasize icons in UI: Ensure to use universal icons and photos instead of text. The icons should be consistent across building type, department, etc. Moreover, ensure to supplement with photos of buildings instead of just text names. 

- Voice Control support: Much like for those with physical impairments, it is crucial to provide clear content descriptions so Voice Control users can trigger actions by name. Moreover, users should be able to speak the destinations and listen to verbal/spoken turn-by-turn guidance. In short, ensure voice-guided navigation and screen-reading support.

# 4. Epilepsy
According to the World Health Organization, around 50 million people worldwide have epilepsy, making it one of the most common neurological diseases globally.

- Strobe-free design: Do not include any content flashing between 3Hz and 30Hz. 
- Reduced motion: Disable non-essential sliding / zooming animations.
- Static media: Replace auto playing videos or GIFs with "tap to play video”.

# 5. Neurodivergence
- Predictable layout: Ensure consistent UI patterns. This makes the app easier on the mind & overall easier to use, as well.
- Quiet routes: Include the option, when requesting directions from/to a class and/or a building, to suggest paths that avoid high-traffic or noisy areas.
- Literal instructions: Use direct, unambiguous language and simple sentences in the instructions (e.g., "Go to the red door").

## LIBRARIES
*Note: These libraries are re-referenced in [Libraries](https://github.com/benjaminsunliu/ConUMap/wiki/Architecture#potential-libraries)*

# 1. Motor Impairments / Restricted Mobility 	
[RN Gesture Handler ](https://docs.swmansion.com/react-native-gesture-handler/)
Provides "declarative" touch logic, making it easier to create large, forgiving tap targets.
Standard React Native touch handling can be a bit slow because it has to communicate back and forth with the js/ts code. This library moves that logic to the Native side. It lets you define Hit Slops (making the clickable area bigger than the actual button) to help students with physical impairments hit their targets.

Pros:
- Operates on the Native thread, ensuring that touch responses feel "snappy" even when the app is loading a map.
- Allows for Simultaneous Recognition, meaning a student can pan the map and zoom at the same time without the UI locking up.
- Uses State-based logic, making it easy to program different behaviors for a "Long Press" versus a "Force Touch."

Cons:
- Setup is a bit complex because it requires Native Linking in the Android and iOS project files.
- Can interfere with the Navigation Stack if you don't configure the gesture "bubbles" correctly.
- Harder to simulate and test in a web-based emulator.

# 2. Illiteracy / Visual Impairments
[React Native TTS](https://github.com/ak1394/react-native-tts)
Converts navigation text into spoken turn-by-turn directions.
The library goes into the phone’s Native Speech Synthesis API & turns text strings into spoken audio. For students who struggle with literacy, this acts as an Accessibility Layer that interprets the screen data and reads it out through the device.

Pros:
- Utilizes Native Engine Integration, meaning it doesn't need the cloud and works with zero latency.
- Supports Audio Session Management, which allows for ducking (eg. lowering the volume of other apps like Spotify) during navigation.
- Offers granularity in speech control, letting you adjust the pitch, rate, and voice quality.

Cons:
- Voice availability is device-dependent, so a budget Android might sound different than a new iPhone.
- Requires Lifecycle Management to make sure the app doesn't keep talking after the student closes the screen.

# 3. Illiteracy / Hearing Impairments
[React Native Voice](https://github.com/react-native-voice/voice) 
Enables voice-to-text building selection (eg. "take me to Hall Building").
This is a wrapper for Automatic Speech Recognition (ASR). It lets students talk to the app instead of typing. It converts voice waves into text data that the app can use to search for buildings or shuttle times. Useful for input accessibility, especially for users with motor impairments.

Pros:
- Provides Real-time Transcription, so the user sees partial results immediately while they speak.
- Supports Event-driven programming, letting the app trigger actions automatically as soon as it recognizes a keyword.
- Uses On-device Recognition when available, which is better for privacy and speed.

Cons:
- Very sensitive to ambient noise, which can cause a high Word Error Rate (WER) on a busy campus.
- Requires manifest permissions (eg. mic access), which can be a privacy block for some users.

# 4. Epilepsy & Neurodivergence
[React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/)
Includes useReducedMotion to automatically disable animations if the user's system settings require it.
Reanimated uses something called worklets to run animations separately, which is a lifesaver for students with epilepsy because it ensures movement is consistent and never "stutters" or flashes.

Pros:
- Offloads execution to the UI thread, which prevents frame drops and such that can trigger sensory issues.
- Supports declarative animations, making it easier to maintain a reduceMotion state across the whole app.
- Uses synchronous updates, so the UI stays perfectly in sync with user touches.

Cons:
- The Worklet syntax is tricky and has a steep learning curve
- Debugging can be a pain because the code runs in a different JavaScript runtime than the rest of the app.


### Mapping & Geolocation (The "Outdoor Directions" Logic)
For our SGW and Loyola campus navigation, these are the heavy hitters:

[react-native-maps](https://github.com/react-native-maps/react-native-maps): 
The primary library for Google Maps integration. It supports Polylines (drawing the walking route) and Markers (building photos for landmarks).
The library provides the MapView component, which acts as a window into Google Maps. We'll use Polylines to draw the route between SGW and Loyola. You can also use custom overlays to highlight building footprints, which helps neurodivergent users understand the physical boundaries of the campus.

Pros:
- Supports Native Rendering, so zooming and panning are handled by the phone's GPU.
- Allows for Marker Clustering, which keeps the map clean by grouping icons together until you zoom in.
- Easily handles GeoJSON data (if needed), making it simple to import campus-specific map layers.

Cons:
- Rendering too many layers can cause the phone to heat up and/or lag.
- Google *might charge fees* if the app hits a very high number of map loads.
- Styling the map (like using "Dark Mode") requires a JSON style object that can be annoying to maintain.

[react-native-geolocation-service](https://github.com/Agontuk/react-native-geolocation-service): 
More accurate than the default RN location API; essential for pinpointing which campus the student is currently on.
It interfaces with the Fused Location Provider on Android and CoreLocation on iOS. It is the most reliable way to get a user’s coordinates. Seems crucial for the shuttle feature because it tells the app exactly how far the student is from the bus stop.

Pros:
- Offers High-fidelity Polling, giving you very accurate latitude and longitude data.
- Includes a Distance Filter, so the app only re-calculates the route when the student has moved a certain number of meters.
- Better Permission Lifecycle handling than the default React Native location tool.

Cons:
- Significant battery usage when set to the highest accuracy mode.
- Can have a slow Time to First Fix, meaning the "blue dot" might take a few seconds to appear.
- Requires strict Privacy Policy disclosures for the App Store and Play Store.

[React Navigation](https://reactnavigation.org/): 
The standard for moving between screens. It is fully compatible with screen readers and supports "Deep Linking" (e.g., a link from a Concordia email can open the app directly to a specific building).


### Additional Documentation for Accessibility & APIs
[React Native Accessibility Guide](https://reactnative.dev/docs/accessibility): Documentation on accessibilityLabel, accessibilityHint, and accessible props.

[WCAG Mobile Accessibility Standards](https://www.w3.org/WAI/standards-guidelines/mobile/): The global gold standard for mobile accessibility.

[Google Maps Platform Documentation](https://developers.google.com/maps/documentation): Essential for managing API keys and fetching directions between the two campuses.