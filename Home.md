Welcome to the CAN-car-Screen wiki!

UI Elements

- All elements are based off the same structure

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

WarningLevel and RedLine define the yellow and red Region
values below 0 are blue
