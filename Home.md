Welcome to the CAN-car-Screen wiki!

UI Elements

All active elements are based off the same structure. The static portions of the Dials are drawn on start-up 

```cpp
struct DataPoint {
  double value;
  double lastValue;
  double minValue;
  double maxValue;
  int decimalPoints;
  int warningValue;
  int redLine;
  int uiType;
  int xPos;
  int yPos;
  char label[12];
};
```

uiTypes are broken down in to
```cpp
Dial = 1
BarGraph = 2
```

Dial:

![image](https://user-images.githubusercontent.com/66495580/227245747-d91b6ea2-c30b-40df-8b8e-534a02fad89e.png)

WarningLevel and RedLine define the yellow and red Regions.
Values below 0 are blue

Bar Graph:

![image](https://user-images.githubusercontent.com/66495580/227246853-320c3d27-0a3b-4a0a-86bb-5e10a996befa.png)

Again WarningLevel and RedLine define the yellow and red Regions.

Text:
Static Text is defined by this structure:
```cpp
struct StaticText {
  int xPos;
  int yPos;
  int textSize;
  char text[16];
};
```
It is drawn to the display only on start-up

![image](https://user-images.githubusercontent.com/66495580/227247958-0657d0e4-87f2-482a-882f-9684ecd66904.png)




