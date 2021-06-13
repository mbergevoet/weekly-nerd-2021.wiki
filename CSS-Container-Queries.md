# CSS Container Queries

I think I know what container queries are but I've never had to use them before. I wish it had been in the CSS To The Rescue course as I'm only scratching the surface in this article. 

## What are container queries

Container queries allow containers to be seperate from each other and have unique styling depending on the screen size of a user. As the word queries suggests, it is basicly the same as media queries but instead working for the whole viewport it works only for a container. The syntax for container queries is also quite similar to media queries. You can see the syntax below.

```css
@container (min-width: 312px) {
  .child-container {
    display: flex;
    flex-wrap: wrap;
  }
}
```

As you can see in the image below you can change the layout of just the container of the content with container queries.

![Stuff](https://i.imgur.com/coPfGuy.png)

The good thing about container queries is that you don't have to change everything about the container of the screen gets smaller or bigger. 

Container queries take multiple types of values such as em, px or ch

## Importance

Container queries allow developers to work more component based. This means you can reuse the same styling multiple times for different content. This makes writing CSS a lot more effecient. 

## How do container queries work

## Container queries use cases

## Sources
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries

https://www.smashingmagazine.com/2021/05/complete-guide-css-container-queries/

https://css-tricks.com/say-hello-to-css-container-queries/

https://ethanmarcotte.com/wrote/on-container-queries/