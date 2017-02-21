The `Animation`class constructs objects that represent all the LEDs attached to the physical Jewelbot. There are 4 LEDs total that are connected to the Jewelbot.

See Also:
* [LEDs](https://github.com/Jewelbots/arduino-friendship/wiki/Leds)

## **COMPONENT INTIALIZATION**

```js
Animation animation;
//naming the variable type and then the name of variable.
```

## **PARAMETERS**

| Property   | Type   | Value/Description |
| :---:      |:---:   |     :---:         |
| ColorLabel | char   | Preset RGB values. RED, GREEN, BLUE, YELLOW, MAGENTA, CYAN, WHITE   |

## **API**

* **.rainbows()**

  This function has your Jewelbot flash a rainbow color animation.

  ```js
  Animation animation;
  animation.rainbows();
  ```
* **.jewelbots_logo()**

  This function has your Jewelbot showing the colors of the Jewelbot logo on all 4 of the LEDs.

  ```js
  Animation animation;
  animation.jewelbots_logo();
  ```
* **.breathe_single_color(ColorLabel color)**

  This function has your Jewelbot breathe a single color on all 4 of the LED.

  ```js
  Animation animation;
  animation.breathe_single_color(GREEN);
  ```
