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
