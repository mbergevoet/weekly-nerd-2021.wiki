# CSS Container Queries

I think I know what container queries are but I've never had to use them before. I wish it had been in the CSS To The Rescue course as I'm only scratching the surface in this article. 

## What are container queries

Container queries allow containers to have have unique styling depending on the screen size of a user. Only the elements inside a container change within it. As the word queries suggests, it is basicly the same as media queries but instead working for the whole viewport it works only for a container. 

As you can see in the image below you can change the layout of just the container of the content with container queries.

![container queries](https://i.imgur.com/coPfGuy.png) 

The syntax for container queries is also quite similar to media queries. You can see an example of the syntax below.

```css
@container (min-width: 312px) {
  .child-container {
    display: flex;
    flex-wrap: wrap;
  }
}
```

## What is a container?

When talking about a container, what do we actually mean by this? What defines a container? As a developer you mostly refer to a container as an element that has smaller elements insde of it. But what if I told you there is a CSS property which makes a container a container. It's as easy as it sounds, introducing the `contain:` propery.

Container queries take multiple types of values such as em, px or ch

## Importance

Container queries allow developers to work more component based. Through the years this has become common practice for developers when using frameworks. Container queries fit right in and allow for even more flexible components.

## How do container queries work

## Container queries use cases

## Wrapping up



## Sources
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries

https://www.smashingmagazine.com/2021/05/complete-guide-css-container-queries/

https://css-tricks.com/say-hello-to-css-container-queries/

https://ethanmarcotte.com/wrote/on-container-queries/