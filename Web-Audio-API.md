# Web Audio API

For the meesterproef I had to learn how to work with the Web Audio API and some libraries

## What is the Web Audio API

the Web Audio API allows you to use the browser to play sounds. You can add audio sources, add effects to the audio and visualize audio. According to MDN audio is handled inside a audio context. This allows the audio to be used in modular routing. Audio operations are performed with audio nodes, which are linked together to form an audio routing graph.

The cycle of the the Web Audio API goed something like the following. First an audio context is created. Inside the context the audio is loaded as sample or oscillator or stream. Then you can create effect nodes which changes the way the audio sounds. You can then choose a destination (we'll see this term appear once more in Tone.js) which most of the time are just your speakers or headphones of your computer. And finally you can connect the sources up to the effects which will then be connected to the destination.  

All the interfaces and functions [here](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API#web_audio_api_interfaces
) 
## How does it work

I'm going over the vanilla implementation of the Web Audio API now. 

You can create and audio context like this

```js
const audioContext = new AudioContext();
```

The vanilla way to load in sounds or samples would be through an `<audio>` tag
```hmtl
<audio src="sample.wav"></audio>
```

Then you select in in JavaScript like you normaly would with other elements.

```js
const audioElement = document.querySelector('audio');
const audioContext = new AudioContext();
let track = audioCtx.createMediaElementSource(audioElement);

const gainNode = audioContext.createGain();
const waveShaperNode = audioContext.reateWaveShaper()();

track.connect(gainNode).connect(WaveShaperNode).connect(audioContext.destination);
```
In the code snippet above you can see how the cycle works in code. You select the audio and create a new audio context. Then you apply the effects, in this case `gain` and `waveShaper`. These have their own properties and parameters that can be customized just like every other effect. And at the end you link the effects to the destination

When working with the web audio API during the meesterproef the same warning kept recurring. 

![error](https://i.imgur.com/ApA8PaF.png)

This warning warns developers to only have audio trigger once a user interacts with the page. It seems quite logical to have it work like this as you don't want to be blasted by some song once you come on a page for the first time. The also applies to the libraries I'm about the discribe now since their an extention and build upon the vanilla Web Audio API.

## Libraries

Both Blip. and Tone.js can be installed via npm or imported with a `<script>` tag in your html page.

```
$ npm install blip

$ npm install tone.js
```

```html
<script src="https://cdn.rawgit.com/jshanley/blip/master/blip.min.js"></script>
<script type="module" src="https://unpkg.com/tone@14.7.77/build/Tone.js"></script>
```

**Blip.**

Blip simplifies the way the default Web audio API handles audio. Blip has a sample, a clip and a loop functionality. 

With the use of some code snippets from my project I will demonstrate how to use this incredibly simple library.

First you need to load in the samples. Blip does this asynchronously. You specify the name you want to give to the sample. You will use this name to create a clip which will be inside another variable. After the name comes the path to where the sample is located in your file tree.
```js
blip.sampleLoader()
        .samples({
            'kick': `./sounds/kick.wav`,
            'snare': `./sounds/snare.wav`,
            'hihat': `./sounds/hihat.wav`,
        })
        .done(callback)
        .load();
``` 

Once the samples have loaded a callback function is triggerd. Inside this callback you are able to make clips from the samples and have them loop to create a beat or music. In my case I used it to make a simple beat.

```js
var kick = blip.clip().sample('kick')
var snare = blip.clip().sample('snare')
var hihat = blip.clip().sample('hihat')
```

I will put the samples in to variables or clips in Blip terms so I can use it to make loops.

```js
function loaded() {

   var kick = blip.clip().sample('kick')

   kickBeat = blip.loop()
            .tempo(150)
            .data([0, 1, 0, 0, 0, 1, 0, 0])
            .tick(function (t, d) {
                if (d) {
                    kick.play(t)
                }
               });

   kickBeat.start()
   kickBeat.stop()
}
```

Now comes the fun part. A Blip loop consists out of three parts. `.tempo()`, which represents the beats per minute the loop should be played in. `.data()` allows you to time when a sample is played. It has to be an array of numbers for it to work. The numbers can either be 0's or 1's or decimal numbers between 0 and 1. Then `.tick()` allows you to use which sample is used for the loop. If you provided a `.data()` you can chech for it if it's there and then play the sample with `.play()`. And to get the actual sound out of the browser you have to call `.start()`. And as you might think you make the loop stop with `.stop()`.

One downside of this easy library is that it is so barebones that indivitual instruments such as a kick, snare and hihat need to have their own loop. You can't have them all three in one. But to make sure the intruments play in sync you can start them at the exact same moment and use the same bpm for each loop.

I used this sampler instead of Tone.js' one because the looping was a lot easier to figure out. It turns out Tone.js has a sampler as well and can be used to make beats but I didn't know that from the beginning plus I think Blip is a lot easier to understand for starters like me who have never used a Web Audio Library.

**Tone.js**

Tone.js is interesting because it is a really versatile librabry. It's basicly music producing software without an interface and instead has code. A lot of the terminology also is derived from music producing software. Terms like oscillator, attack, release, sine shaped tones, sawtooth shaped tones, square shaped tones.

The API documentation is quite extensive which is nice but it also doesn't make a whole lot of sense. So a lot of the code I will show now may not be the best as I had to figure it all out by myself with a lot of trial and error. In my project I mostly use it to make synths with and apply weird and cool effects to the melodies. But once you understand it better you can do a lot of great things with it.

## Sources

https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Using_Web_Audio_API

https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API

https://jshanley.github.io/blip/

https://tonejs.github.io/