# Webpack

I've heard the term Webpack a few times now and I still don't really know what it is or what it does exactly. To give myself  a bit of a head start when I eventually start using Webpack I decided to do some research on it and write this article to better understand it.

## What is Webpack?

First off, what is it? <br> 
Webpack is a buildprocess for JavaScript applications that bundles and converts code into something the browser can understand. If you're working with JavaScript modules or Next.js or SASS the browser doesn't directly understand what is being written. But if you use Webpack it can all be converted and bundled in to JavaScript (with the use of Babel) and CSS the browser can understand. In a way it's similair to Gulp, which also bundles and optimizes your code when working with the programming languages I just described.

## How to use Webpack

To use Webpack you need to install it first. Just like other build processes it can be installed via npm. And to be able to use it in the command line you also have to install the CLI.

```
$ npm install --save-dev webpack
$ npm install --save-dev webpack-cli
```

Now the file structure has to be made in such a way that the course code can be proccesed in to distribution code. This is done by creating a `src` folder and a `dist` folder. The distrubution code will be interpreted by the browser as it's name suggests.

To avoid having to type a long list of commands into the CLI you can use a webpack config file (`webpack.config.js`) to the most of the work for you. But according to the Webpack website it isn't strictly required to have one as of version 4. 

A config file can be automaticly generated with
```
$ npx webpack --config webpack.config.js
```

Config files can get really complicated so I won't eleborate more on them.

Just like with Gulp or other build processes you can make a build script in your package.json.
```js
"scripts": {
   "build": "webpack"
}
```

## Situations to use Webpack

## Pro's & Con's

## Sources:
https://webpack.js.org/
