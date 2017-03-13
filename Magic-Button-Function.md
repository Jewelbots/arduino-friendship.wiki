There is only one `Magic Button` function that allows you to change the effect of a button press and only under a specific circumstance. A single button press function is available when the Jewelbot is unplugged and doesn't have any friends to show.  This function will allow you to code up a really cool effect and show it off to your friends, while keeping all the friendship functionality.

You can use any of these functions below independently or all together within the button press function. 

See Also:
* [LEDs](https://github.com/Jewelbots/arduino-friendship/wiki/Leds)
* [LED Animations](https://github.com/Jewelbots/arduino-friendship/wiki/LED-Animations)
* [Buzzer](https://github.com/Jewelbots/arduino-friendship/wiki/Buzzer)


## **COMPONENT INITIALIZATION**

```js
// To use the Magic Button in Arduino,
// use the following functions to define what happens

void button_press(void){
   // Define what happens when the Magic Button is pressed quickly
   // (when the Jewelbot is not plugged into power)
}

// You also have to tell Arduino that you would like to use the button
// Run this command in the setup function:

void setup() {
    set_arduino_button();
}

```


## **API**
* button_press(void)
```js
  LED led;
  void button_press(void){
    led.turn_on_single(NW, GREEN);
  }
```



 