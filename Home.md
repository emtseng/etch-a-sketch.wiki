For this lab I used potentiometers for the X and Y inputs of my etch-a-sketch and a reset button for the "shake". For my extra feature, I added the ability to change colors on the web client while drawing.

[Video here.](https://vimeo.com/261877419)

![](https://dl.dropboxusercontent.com/s/uzwkbit2hcufyeu/IMG_7886.JPG?dl=0)

![](https://dl.dropboxusercontent.com/s/lmy8qojkzijaec5/Screen%20Shot%202018-03-23%20at%202.03.51%20PM.png?dl=0)

# Questions

## Part A. Node canvas

**1. Where in this code does the drawing occur?**

Drawing occurs in this socket handler:

```js
socket.on('new-pos', function(newPosition) { // handling new sensor values

//TODO: Map the incoming 10-bit numbers to the height and width of the screen.
// See https://github.com/soulwire/sketch.js/wiki/API for sketch references

if(firstMessage){ // if its the first message store that value as previous
      firstMessage=false;
        previousPosition=newPosition;
      }else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.fillStyle = ctx.strokeStyle = COLOUR;
        ctx.lineWidth = radius;
        ctx.beginPath();  //begin a adrawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
        ctx.lineTo( newPosition[0],  newPosition[1]); // to
        ctx.stroke(); // and only draw a stroke
        previousPosition=newPosition; // update to the new position.
       }
```

**2. What are the inputs to the drawing function?**

The drawing function takes new sensor values via ```newPosition```, the param passed on a "new-pos" event to the socket. On the server side, this value is emitted in a "new-pos" event via io in the code below. This all, of course, originates from the sensor data written to Serial in sensorCode.ino.

```c++
serial.pipe(parser);
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }else{ // any other data we try to forward by spliting it
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
  }
});
```

**3. How can the screen be cleared?**

The screen can be cleared by emitting a _reset_ event to the socket, which clears the canvas in its handler:

```js
    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    });
```


## Part B. Etch-a-sketch 

**1. Describe which sensors you are using as inputs and why.**

I'm using two potentiometers, because they actually map onto this use case -- there's a limited range of x- and y-values -- and because the rotary encoders were in short supply.

**2. In what format does the server expect the X & Y values from the Arduino?**

The server expects a string. Valid drawing values will be presented as a comma-delimited string "<X>,<Y>". Reset commands will be a string "rst".

```js
var transmitData = [data.split(',')[0],data.split(',')[1]];
```

**3. What else does the Arduino need to do? The sensorCode folder has an almost working example.**

The Arduino needs to:
1. Set an interval for reading new data
2. Begin the Serial connection with a baudrate of 115200
3. Process values from the chosen sensor
4. Convert them into a string
5. Write them to Serial
6. Handle the "reset" condition -- process a sensor input for whether or not you want to reset
7. If that reset condition is true (i.e. if a button is pressed), write "rst" to Serial

**4. What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?**

You basically need X and Y values mapped to the width and height of your canvas container, respectively, with whatever padding your heart desires. I do this in the client code, because the client interfaces with the browser window and has access to the Sketch instance.

**5. How often do you need to be sending data from the Arduino?**

I only want to send data from the Arduino when there is a change.

**6. Include a copy of the Arduino code, and a copy of your Server and client side code.**

See repo.
