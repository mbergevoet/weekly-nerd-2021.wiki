# CSS Container Queries

I thaught I knew what container queries were I never investigated on them. I wish it had been in the CSS To The Rescue course as I'm only scratching the surface in this article. 

## What is a container

When talking about a container, what do we actually mean by this? What defines a container? As a developer you mostly refer to a container as an element that has smaller elements insde of it. But what if I told you there is a CSS property which makes a container a container. It's as easy as it sounds, introducing the `contain:` propery. 

## What are container queries

Container queries allow containers to have unique styling depending on the screen size of a user. Only the elements inside a container change within it. 
As you can see in the image below you can change the layout of just the container of the content with container queries.

Container queries are actually a quite recent addition to CSS. It isn't even fully supported in most browsers yet. Bcause if this you can look at it as a progressive enhancement. You can add queries on top of existing styles to furhter improve the experience for users who have supported browsers. 

Miriam Suzanne had a big influence on the implementation of container queries. She is a well known auther of many articles about container styling. She also works for mozilla and is a web developer herself. 

![container queries](https://i.imgur.com/coPfGuy.png) 

## How do container queries work

As the word queries suggests, it is basicly the same as media queries but instead working for the whole viewport it works only for a container. The syntax for container queries is also quite similar to media queries. You can see an example of the syntax below.

```css
.parent {
   contain: layout inline-size
}

.child {
   padding: 0.5em
   font-size: 1em
}

@container (min-width: 312px) {
  .child {
    padding: 1em
    font-size: 1.5em
  }
}
```
The parent has to be given the `contain` property. This creates a container context and let's the parent know the child can change sizes. Now that we have that defined you can start with the query part. Obiously it has to start "mobile first" which is also common practice with media queries. The smallest size is coded first and as the container grows bigger the stlyes start to change. 


## Importance

Container queries allow developers to work more component based. Through the years this has become common practice for developers when using frameworks. Container queries fit right in and allow for even more flexible components.



## Container queries use cases

## Wrapping up



## Sources
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries

https://www.smashingmagazine.com/2021/05/complete-guide-css-container-queries/

https://css-tricks.com/say-hello-to-css-container-queries/

https://ethanmarcotte.com/wrote/on-container-queries/