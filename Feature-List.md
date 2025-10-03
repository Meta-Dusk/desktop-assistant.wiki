# Current Features

Below are the current features as of version **0.4.1**:

| Feature | Description |
| ----------- | ----------- |
| **Hatune Miku** | So far, only Hatsune Miku will be implemented. New characters may be introduced in the near future and might even have a feature regarding customizing your own character sprite sheet. More on that in the future. |
| **Randomized Movement** | Miku can move randomly horizontally only. A new movement direction may be introduced in the near future. But, as of now, she can only move horizontally, whilst bobbing up and down. Her movement might get a bit buggy at times, like occasionally low FPS when rendering her movements. This doesn't impact her responsiveness but might be a little visually jarring for some. |
| **Randomized Messages** | Miku has a moderately sized list of monologues to choose from. You can get her to say these by simply interacting with her or just letting her be. Refer to the **Controls** section in the home page of the [Wiki](https://github.com/Meta-Dusk/DesktopAssistant/wiki) |
| **Different Expressions** | Miku boasts at least 9 different expressions that she can choose from. Her expressions change based on your interactions with her, or her own interactions with the environment she is in. The latter, however; currently applies only when she accidentally moves out of the boundaries of your monitor. |
| **Flips** | Miku can do a front flip and a back flip consecutively occasionally during her randomized movement. This is a visual-only feature. |
| **Animations** | As of version **0.4.0**, the animations have been reworked a bit to work like issuing tasks asynchronously. This means, that her movement animations can be interrupted, which will no longer bug out, which is the case for the previous version; **0.3.0**. |
| **A Menu** | Opening and closing the menu showcases an animation. The options of the menu in version **0.4.0** aren't much, but these include the following: <br> > <ins>Exit</ins>: Just exits the application for you. <br> > <ins>Yap</ins>: You can chat with her on command. Even though you already can, by just interacting with her. <br> > <ins>Date and Time</ins>: You can ask Miku for the current date and time as well. <br> |

# Planned Features

The planned features below can be found in the `experimental branch` once development has begun.

| Feature | Description | Completion | Version Implemented |
| ----------- | ----------- | ----------- | ----------- |
| **SFX** | Sound effects for Miku | 0% | - |
| **Easter Eggs** | Some special interactions for Miku | 5% | 0.3.0 -> Current |
| **Extensive Menus** | Add more options and customizability to the menus | 5% | 0.4.1 (Current Pre-Release) |
| **Settings Menu** | For certain stuff | 0% | - |
| **Minigames** | Games that you can play with Miku | 0% | - |
| **Desktop Assistance** | Stuff that could actually assist you with your pc | 0% | - |

# Unintended Behaviors

- You can run multiple instances of Miku, by just simply running the executable again; the result is a shocker... **Mikus Galore!** (There's some visual bugs, such as `z-fighting`, but it does work, and may or may not use a lot of your pc's resources).

> `z-fighting` refers to a rendering issue that occurs usually in games. It's a visual bug, that shows rapid fluctuation between two textures that are overlapping each other on the same layer. This issue can be fixed by simply spacing these layers a bit further from the z-axis, which is why they are referred to as `z-fighting`. As for this app, the *band-aid* solution I've implemented for when you want multiple Mikus in your desktop, is by simply having them only force a `always bring to front` state after movement commands, and for a specified duration (such as a second) only.

Below is what this unintended behavior would look like:

![miku galore preview](https://github.com/user-attachments/assets/9375ed23-2b5c-48ad-a5e9-cedda88ff5a3)