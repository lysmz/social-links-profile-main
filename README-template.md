# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)


**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)
![Social Links Profile](/social-links-profile-main/screenshots/Screenshot%202025-08-06%20at%2020-46-31%20Frontend%20Mentor%20Social%20links%20profile.png)

![Social Links Profile active](/social-links-profile-main/screenshots/Screenshot%202025-08-06%20at%2020-47-19%20Frontend%20Mentor%20Social%20links%20profile.png)

### Links

- Solution URL: [Solution](https://your-solution-url.com)
- Live Site URL: [Page](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox


### What I learned

In this Challenge i finally got around to using transitions to create a more responsive Page, it was a lot of fun. Up to this point i did not realize that it was so simple to make a Page so drastically more interesting.
I also had to adjust a the sizes to fix more narrow screens so I also learned how to use media queries and adjust sizes for mobile screens.
To see how you can add code snippets, see below:

```css
button {
    background-color: var(--grey700);
    text-align: center;
    font-weight: 700;
    color: var(--white);
    width: 100%;
    padding-block: 1rem;
    border-radius: 0.5rem;
    margin-block: 0.5rem;
    border: none;
    transition: color 1s, background-color 1s; 
}
button:hover {
    background-color: var(--green);
    color: var(--grey900);
    cursor: pointer;
    
}


@media  (max-width: 485px) {
    blockquote {
        font-size: 0.75rem;
    }

    main {
        max-width: 15rem;
    }
    h1 {
        font-size: 1.75rem;
    }
}
```

**Note: Delete this note and the content within this section and replace with your own learnings.**

### Continued development

In the Future I would like to create a Button Field like this using JS to create a dynamic list of buttons depending on a javascript array. i also though about attaching item into the DOM upon the Page finishing loading, all interesting new features for me to explore. 

### Useful resources

- [How Transitions work](https://developer.mozilla.org/de/docs/Web/CSS/transition) - This helped me for for creating an interactive page. I really liked this pattern and will use it going forward.
**Note: Delete this note and replace the list above with resources that helped you during the challenge. These could come in handy for anyone viewing your solution or for yourself when you look back on this project in the future.**

## Author

- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/lysmz)

