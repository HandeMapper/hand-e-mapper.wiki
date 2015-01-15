The gesture detection application protocol interface (API) provides a minimal set of accessible methods allowing the user interface (UI) to remain a separate entity. As such, the UI is not required from this project and any other interface may be implemented instead. The following figure gives a quick overview of the API for the gesture detection and processing:

![Gesture detection API overview](https://drive.google.com/file/d/0B2uRHVxT12p8anAwZzVVZEE1WUE/view?usp=sharing)

The gestures themselves have their own listeners registered which notify when the specific pattern is detected. These gestured should be initialized within the calling interface and registered through the `register(Gesture)` method of the API.
