
What I asked: How can i make a hover state so that when i hover over an element in the "nav a' a slider(of a different colour) comes down

What I used:
nav a::after {
    content: "";
    position: absolute;
    top: -100%;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: #0000FF;
    transition: top 1, height 1s;
}

nav a:hover::after {
    top: 0;
    height: 100%;
}

I then changed the code a little bit of the code, so the time only took 0.5s and added a z-index: -1; to make the green slider appear behind the text and not cover it, I then made the colour the same as the mockup.

