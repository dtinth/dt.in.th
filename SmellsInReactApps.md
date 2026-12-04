---
title: Smells in React Apps (talk)
public: true
created: 2018-01-27
aliases:
  - smells-in-react-apps
updates:
  - date: 2026-11-28
    description: Talk transcript added
---

# Smells in React Apps

:::lead
Recognizing code smells is an important skill that helps you build maintainable software.
:::

::youtube[xBa0_b-5XDw]

This talk is about code and design smells in React applications, based on the experience working in a 2-year-old project with more than 900 components.

Presented at [JSConf.Asia 2018](https://2018.jsconf.asia/)

::cta[Slides]{href="https://speakerdeck.com/dtinth/smells-in-react-apps"}

::cta[Slides (with edited transcript)]{href="https://speakerdeck.com/dtinth/smells-in-react-apps-with-edited-transcript"}

## Transcript

### [00:00] Opening

Sawasdee krub! Good afternoon, everyone. This is my first time giving a full-length talk at a JSConf — a conference outside of Thailand.

First, I'm really grateful to the organizers for having invited me here. The past two days were really awesome, and I'm really excited for today. So let's begin.

### [00:46] Code smells and three books

Today I'm going to talk about **smells in React apps**.

When you talk about code smells, there are several books that talk about code smells and design smells as well. Unfortunately, I don't read many books, so I usually read the articles on the internet and piece them together. These three books — I haven't read them yet.

:::figure[[01:00] The three books on the slide: [Refactoring: Improving the Design of Existing Code](https://martinfowler.com/books/refactoring.html), [Clean Code: A Handbook of Agile Software Craftsmanship](https://www.oreilly.com/library/view/clean-code-a/9780136083238/), and [Agile Software Development, Principles, Patterns, and Practices](https://www.goodreads.com/work/editions/82011-agile-software-development-principles-patterns-and-practices).]{.framed}
![Slide listing three books about code smells](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b5-ee39-7d3d-a241-32ee93b98fb4-smells-in-react-apps/frame-0002.webp)
:::

The contents that I'm going to present today are mainly based on my experience, so maybe they are not perfectly aligned with those books, and maybe I use different terms than them, but I really hope they will be useful to you.

### [01:31] About me

My name is Thai, and I come from Thailand — I'm a Thai person.

:::figure[[01:35] About me: Thai Pangsakulyanont ([@dtinth](https://dt.in.th)).]{.framed}
![About me slide: Thai Pangsakulyanont, @dtinth](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b5-f167-77f3-8128-ac5bc9843956-smells-in-react-apps/frame-0003.webp)
:::

This is my Twitter ID, [@dtinth](https://twitter.com/dtinth). If you have any feedback about this talk, please tweet it to me — I would really appreciate it. You can also find me on [GitHub](https://github.com/dtinth) as well. With that said, let's start.

### [01:59] Building software for fun

I really like to build software for fun, just like [Tim Holman](https://tholman.com) said in his [previous talk](https://youtu.be/04zfAyPD9Tk). In my free time I really like to work on side projects. This is one:

:::figure[[02:12] [dtinth/midi-instruments](https://github.com/dtinth/midi-instruments) — web-based musical instruments.]{.framed}
![Slide showing dtinth/midi-instruments, a web-based musical instrument](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b5-f72b-7f46-b8e8-de386bf2997b-smells-in-react-apps/frame-0004.webp)
:::

This one is a web-based musical instrument, and there are several instruments you can choose from. I demoed it in a lightning talk at JSConf Asia 2016.

Sometimes I feel like doing something a bit silly, so here I created a Windows 2000 theme for the Atom text editor:

:::figure[[02:25] [dtinth/atom-aesthetic-ui](https://github.com/dtinth/atom-aesthetic-ui) — a Windows 2000 theme for the Atom text editor.]{.framed}
![Slide showing dtinth/atom-aesthetic-ui, a Windows 2000 theme for Atom](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b5-fa15-7a0f-8e67-97771b729662-smells-in-react-apps/frame-0005.webp)
:::

The main challenge here was to replicate the tree view in Windows in a pixel-perfect way, using just CSS, so this was really fun.

Other times I want to play a music game like a DJ, so I need a turntable. I put a phone in a dish and let it send the gyroscope signal to the game:

:::figure[[02:55] Gyroscratch — [dtinth/GyroscratchAndroid](https://github.com/dtinth/GyroscratchAndroid) and [bemusic/gyroscratch-web](https://github.com/bemusic/gyroscratch-web).]{.framed}
![Slide showing the Gyroscratch project: a phone in a dish used as a turntable](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b5-fd32-76db-9ff8-c350e34256fc-smells-in-react-apps/frame-0006.webp)
:::

### [03:06] 7,000 lines of untestable code

That's some of my projects. For me, the fun part is really important, because that makes coding a fulfilling thing to do and makes it feel good. And coding as a hobby also improves my professional coding skills.

I'm also really interested in how to make software maintainable. In one of my old projects, about 10 years ago, I put a lot of effort into developing it, but at that time I didn't know about software engineering stuff. I kept on coding and coding and coding, and over time it became less maintainable, until we had 7,000 lines of untestable code.

At that point, when I did something or fixed something, another bug appeared. You remember the last demo — the bug simulator? So now maintaining it was not fun. Later I learned about software engineering, so I felt like I wanted to improve the codebase and add tests, but I had 7,000 lines of untestable code, so that was also not fun.

A side project, I think, should be fun — not a burden and this huge boring task. So I started to feel that I'd rather do something else, and the development of that project stopped. That's sad, because I spent years working on it.

What I learned here is that sustainability really matters. So now, when I work on a new project, I have to make sure that it will not end up like that one.

### [04:36] Many paths to maintainability

That's why I'm really interested in this stuff. As you know, there are so many contributing factors and so many techniques you can use to make software maintainable.

:::figure[[04:52] Some of the techniques for maintainability: object-oriented analysis and design, clean architecture, functional programming, automated testing, continuous integration, linting, type systems, modularization, componentization, code smells, …]{.framed}
![Slide listing maintainability techniques: object-oriented analysis and design, clean architecture, functional programming, automated testing, continuous integration, linting, type systems, modularization, componentization, code smells](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-033d-715b-8de0-382f26fc02b0-smells-in-react-apps/frame-0008.webp)
:::

### [05:00] Bemuse (2014): setting up for maintainability

In 2014, I started working on a new project, and it's called [bemuse](https://github.com/bemusic/bemuse). It is a web-based, open-source music game using HTML5 technologies.

:::figure[[05:05] [bemusic/bemuse](https://github.com/bemusic/bemuse) — a web-based, open-source music game.]{.framed}
![Slide showing gameplay of bemusic/bemuse, a web-based music game](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-0a86-70fd-b71a-ee31823fdc39-smells-in-react-apps/frame-0009.webp)
:::

I have the game with me as well, so if you want to try a demo, you can approach me. I want to make it great — I want people to play this game — so I need to make sure that this project is maintainable. I organized my code into modules and used [Webpack](https://webpack.js.org/) to bundle them together. I set up [ESLint](https://eslint.org/) to catch common errors and enforce a consistent coding style. I set up unit testing, continuous integration and deployment, and I track my code coverage.

:::figure[[05:30] The bemuse codebase organized into modules and bundled with Webpack.]{.framed}
![Slide showing the bemuse source tree organized into modules, bundled with webpack](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-0fab-7277-88f1-f369bd02cac6-smells-in-react-apps/frame-0010.webp)
:::

That took me three weeks to set up. I just spent three weeks setting up the project without doing any game development. That sounds pretty long compared to other projects, but the result is that it made a huge impact.

The unit tests helped me switch from one library to the other without fear that I would break the game. A decoupled architecture allowed me to try out different view libraries — I tried two times without having to rewrite the whole app. And putting implementation details behind an interface lets me switch to a new backend service without having to make a sweeping change across the whole codebase. Also, some features I can prototype in one night.

In that project I learned that a good codebase is like a clean table, where I can experiment quickly and prototype new ideas right away without having to first move so much stuff that's getting in my way. After I implement the idea, if the experiment was successful, I try to refactor the codebase to be clean again, ready for more experiments to come in the future. I've been maintaining this for about three years now, and I'm still maintaining it.

### [07:05] Taskworld (2018): React and Redux at scale

Now I'm working as a frontend architect at [Taskworld](https://taskworld.com/). Our app is based on React and Redux. We have many features. This is our tree view, and this is just the Redux store.

:::figure[[07:32] The Taskworld app: the Redux store, 900+ components — over 2 years, 20+ engineers worked on it.]{.framed}
![Stage screen showing the Taskworld Redux store tree and 900+ React components; over 2 years, 20+ engineers worked on it](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-12cb-73d7-97fa-18808692087d-smells-in-react-apps/frame-0011.webp)
:::

We have more than 900 components, and over two years, more than twenty engineers have worked on it. It is a challenge for us to keep innovating new features and at the same time make sure the code is maintainable. We have to strike a healthy balance between minimizing technical debt and shortening the time to market. Pretty challenging.

### [07:48] Communication: a hack behind an interface

As I said, there are many contributing factors to maintainability, but the things that I've listed here are technical stuff. When I worked in a team, I learned that the most important thing really is communication.

You're going to see a lot of code starting from this slide, so let's see an example now. I created a module called MusicPreviewer, and it exports five functions.

:::figure[[08:16] The MusicPreviewer module exports five functions; each delegates to `getInstance()`.]{.framed}
![Slide showing the MusicPreviewer module exporting five functions: preload, enable, disable, go, preview](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-15a3-7288-854f-490e8e167e96-smells-in-react-apps/frame-0012.webp)
:::

The rest of the app only needs to know about these five functions to use it. They don't need to know that behind the interface of those five functions lies a big, complicated, ugly hack.

:::figure[[08:35] The complicated hack behind the interface — nested loops, ifs, and try/catch blocks.]{.framed}
![Slide showing the complicated implementation code of createMusicPreviewer](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-188b-7922-89bd-8bdf9eae897f-smells-in-react-apps/frame-0013.webp)
:::

You can see a `for` inside an `if`, and an `if` inside an `if` inside a `for` in here. And there's a `catch` block inside a `try` inside an `if` in another `if` in the `for`.

In principle this would work fine, because the code stays behind the interface and other parts of the software are not affected by it. But in practice, another developer may be looking for a technical solution and stumble upon my hack. Since I didn't clearly communicate that the code they are seeing is a hack, it got duplicated.

So it's really important to communicate with other developers: when you're writing code, you have to communicate why you're doing it, and whether it is the best practice — whether it is the way other people should take as an example.

Another important factor is having effective code reviews. And to do effective code reviews, in my opinion, we should learn to recognize smells inside our code. And this is what I'm going to talk about today.

### [09:41] Smell #1: Information leaks

The first kind of smell I call it **information leaks**.

:::figure[[09:46] Smell #1: “Information leaks”.]{.framed}
![Slide reading: Information leaks](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-1def-7997-b6a7-559827d1d079-smells-in-react-apps/frame-0014.webp)
:::

Let's see another example. In our project we have a standard user interface toolkit which contains the components that are used across the app. One of them is the UserAvatar component. We can use this component to render a user's avatar by specifying the image and the size. We have three sizes to choose from: small, medium, and large. Maybe that's a bit too large. Okay.

:::figure[[10:15] `<UserAvatar>` with `size='small'`, `'medium'`, and `'large'`.]{.framed}
![Slide showing UserAvatar rendered with size small, medium, and large](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-214d-70ff-86da-cd8dc70e9257-smells-in-react-apps/frame-0015.webp)
:::

Later, as we develop our app, we need to implement new features, so the code changes over time. We have to implement the messaging system, and we got the design — this is how a message should look like. On the left we have the avatar; on the right, some text. This should be straightforward.

:::figure[[10:26] New feature: the messaging system — avatar on the left, text on the right.]{.framed}
![Slide announcing a new feature: the messaging system, with a message design mockup](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-2686-717a-a2b3-f2fde12341ac-smells-in-react-apps/frame-0016.webp)
:::

So I looked at the UserAvatar component, and I saw that the size that we need to use is not there. To fix this, we need to add a new size. But we already have small, medium, and large — what should we put in here? Medium-large? Quite large? Okay, so we did the most obvious thing that makes perfect sense: we name it appropriately, `message`, because it's only used in one place — the message, right?

:::figure[[11:20] The new size is named `size='message'` — after the one feature that uses it.]{.framed}
![Slide showing UserAvatar used with size='message'](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-31dd-76b2-bd06-f0642baf79bf-smells-in-react-apps/frame-0017.webp)
:::

Does this smell a bit to you? Yeah. Let's keep going for now. A few months later, I start seeing this everywhere, in other places that are not related to the message at all. So what happened here? Let's step out a bit. We have the Message component, which belongs to a specific feature. We have the UserAvatar, which is a generic user interface component. The message wants to show an avatar, so it uses that component. In turn, that component knows how big the avatar should be — so it's aware of the messaging system.

:::figure[[11:45] The leak: the specific feature (Message) uses the generic component (UserAvatar), but the knowledge of how big the avatar should be lives in the generic component.]{.framed}
![Diagram: the specific feature Message uses the generic component UserAvatar, which knows the avatar size](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-34cc-7efa-8514-c6cda65ffe2a-smells-in-react-apps/frame-0018.webp)
:::

When I see this, I think that some information is leaking here, because now the message knows how to render itself, but it doesn't know how big the avatar should be. Instead, that knowledge is leaked into the UserAvatar component. The leak here is that information about a specific feature leaked into a generic component, making the component less generic and more awkward to reuse.

### [12:27] Making the generic component more flexible

Another reason why this happened is that maybe our generic component is not flexible enough. So we're going to try to make it more flexible to fix this. We used to have four sizes; now we have eight sizes. Now the message can pick a size from the catalog, and we don't need to make any awkward change to it anymore.

:::figure[[12:50] With a fuller size catalog, the Message feature simply picks size M from the generic UserAvatar.]{.framed}
![Slide showing the Message feature picking size M from the UserAvatar size catalog](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-37c1-72f9-bb5d-04185f9afb40-smells-in-react-apps/frame-0019.webp)
:::

But there's still a pitfall here. What would happen if we want to make a new size between L and XL? We may need to adjust the size table again, and maybe we have to go through the codebase and move XL to XXL, XXL to XXXL, and so on. Fortunately, at Taskworld this is flexible enough for us, so we don't have to do that.

But if you really want to make it really flexible, you can let the user specify the size in pixels. That's really flexible, but it may go out of control, right?

:::figure[[13:30] Maximum flexibility: `size: PropTypes.number` — the size in pixels.]{.framed}
![Slide showing UserAvatar propTypes with size as PropTypes.number](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-3acc-714e-9620-e1b715062367-smells-in-react-apps/frame-0020.webp)
:::

To keep things under control, you can specify a list of allowed sizes.

:::figure[[13:45] Keeping it under control: `size: PropTypes.oneOf([18, 24, 30, 36, 48, …])`.]{.framed}
![Slide showing UserAvatar propTypes with size as PropTypes.oneOf of allowed pixel values](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-407e-7a78-b947-39c2f38a9f47-smells-in-react-apps/frame-0021.webp)
:::

So, you know, there are trade-offs to all of these three approaches. This is an example where a smell calls for a bit of code restructuring.

### [13:50] A naming problem: the MenuButton

But sometimes all you have to do is just change the name. Let's see another example. Again, we have a standard user interface toolkit: we have a Button which the user can click, and we also have a pop-up menu that the user can select an item from. So help me with this: I have a button, I have a menu… MenuButton! Okay, we're just putting it together.

:::figure[[14:13] A Button plus a pop-up menu: the “Upload file” MenuButton.]{.framed}
![Slide showing an Upload file button with its pop-up menu: Select file on computer, Dropbox, Google Drive, Emergency alert](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-4388-7add-a1fd-5734616ffbd0-smells-in-react-apps/frame-0022.webp)
:::

This menu button — you can click on it, a menu opens, and you can select items from it. But the catch here is that the button must appear to be pressed while the menu is open. Only when the menu is closed can the button return back to the original state.

At first thought, we may again start with the most obvious thing here, which is to make Button accept another prop called `isMenuOpen`, so that if it's true, then it appears to be pressed.

:::figure[[15:00] `Button.propTypes = { children: PropTypes.node, isMenuOpen: PropTypes.bool }` — the Button is now aware of the menu.]{.framed}
![Slide showing Button.propTypes with children and isMenuOpen](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-4648-70a1-ab82-c621e990b790-smells-in-react-apps/frame-0023.webp)
:::

But again, does it smell a bit? That's because now the Button is aware of the menu, which is an entirely unrelated concept. Thinking a bit deeper, we see that the button doesn't really need to know about the menu — it only needs to know whether the button should appear to be depressed.

:::figure[[15:32] Renamed: `isDepressed: PropTypes.bool` — the Button no longer knows about any menu.]{.framed}
![Slide showing Button.propTypes with isMenuOpen renamed to isDepressed](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-491a-78be-9626-673456c4bdd5-smells-in-react-apps/frame-0024.webp)
:::

This example shows us that a simple naming change can entirely communicate a different thing. So when people say "it's just a name" — you know, naming is really important. For this kind of smell, when I review code, I try to ask myself: does this really need to know about that?

:::figure[[15:48] The review question for information leaks: “Does this really need to know about that?”]{.framed}
![Slide reading: When reviewing code — Does this really need to know about that?](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-4e3f-7c15-b1fd-9f17a0b0bad2-smells-in-react-apps/frame-0025.webp)
:::

That's how I do it.

### [15:59] Smell #2: Low cohesion

The second smell I call it **low cohesion**. Cohesion here means that related things stay close together.

:::figure[[15:59] Smell #2: “Low cohesion”.]{.framed}
![Slide reading: Low cohesion](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-8bd7-7b82-a836-5dedd98cd1ce-smells-in-react-apps/frame-0026.webp)
:::

Let's see more examples here. Now for our app, we need to create a navigation bar, and it looks like this.

:::figure[[16:20] The navigation bar to build: “My app” with Home, Explore, and Search.]{.framed}
![Slide showing a navigation bar mockup: My app, Home, Explore, Search](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-9243-7943-abe4-dc666931f702-smells-in-react-apps/frame-0027.webp)
:::

If I use [React Bootstrap](https://react-bootstrap.github.io/), implementing this should be straightforward. First I need a Navbar; inside it, a header which contains the app's name, and then several items, which are shown here.

:::figure[[16:27] The Navigation component with React Bootstrap: `Navbar`, `Navbar.Brand`, and `NavItem`s.]{.framed}
![Slide showing the Navigation component rendering Navbar, Navbar.Brand and NavItems with React Bootstrap](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-953c-7ba3-a1a1-a6bf4c24daa6-smells-in-react-apps/frame-0028.webp)
:::

So that's it. So far so good. Again, we need to implement a new feature, and this time it's going to be the authentication system. We need to update the navbar to display these two guys at the right.

:::figure[[16:45] The authentication feature: Login when logged out, Logout when logged in.]{.framed}
![Slide showing the navbar when logged out (Login) and when logged in (Logout), circled in red](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-9842-7550-89a8-1ddd74fc0304-smells-in-react-apps/frame-0029.webp)
:::

So let's do it. First, I'm going to take in some props so that we can figure out how to display the navbar correctly — we're going to figure out whether the user is logged in or not. And then at the right side of the navbar, we're going to add the navigation item accordingly. Okay. And now this is our presentational component, but we also need to connect to the Redux store. We can do that using the `connect` function from the [react-redux](https://github.com/reduxjs/react-redux) package.

:::figure[[17:30] Connecting to the Redux store with `connect()` from react-redux.]{.framed}
![Slide showing the connect() enhancer selecting currentUser and binding onLogin/onLogout action creators](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-9b28-7d38-9b3e-572777fe9ded-smells-in-react-apps/frame-0030.webp)
:::

So that's it. Now, looking at the component, we can see that it cleanly separates into three concerns: selecting data, dispatching actions into the store, and our rendering logic, which is the presentational component.

:::figure[[17:38] Three concerns, cleanly separated: selecting data from the store, dispatching actions to the store, and rendering logic.]{.framed}
![Slide annotating the three concerns with colored bars: selecting data from store, dispatching action to store, rendering logic](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-9e04-78ec-b99e-88b2bd175842-smells-in-react-apps/frame-0031.webp)
:::

### [17:46] Cross-cutting concerns

Again, we need to implement new features — this time, two new features. Now we need to update the navbar again: when the user is logged in, we need to display the number of unread notifications and messages.

:::figure[[18:00] Two more features: unread Notifications (9) and Messages (9) in the navbar.]{.framed}
![Slide showing the logged-in navbar with Notifications (9) and Messages (9) circled in red](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-a0e5-70ff-8722-0a007794e13f-smells-in-react-apps/frame-0032.webp)
:::

Coming back to our code, we already see the pattern here, so let's go with the flow. First, I'm going to select some data from the store and bind the action creators here. And then here, I'm going to take in some props according to the code at the top. Now going down to the bottom, here's the rendering logic — we are going to add two more items here: the notifications and the messages. That's it.

Maybe we can zoom out a bit here. We can see the pattern that our code is cleanly separated into three concerns. But these concerns are cross-cutting — that means they have to do with many different functionalities of the app.

:::figure[[18:48] Cross-cutting concerns: each concern spans many functionalities of the app.]{.framed}
![Slide titled Cross-cutting concerns, with colored bars spanning the whole Navigation component](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-a602-74cb-a90f-6935d77257ee-smells-in-react-apps/frame-0033.webp)
:::

But if we look from another perspective — from a functionality standpoint — we are going to see that many functional parts are intermixed inside the code.

:::figure[[19:21] From the functionality standpoint: User, Notification, and Message code is intermixed inside Navigation.]{.framed}
![Diagram showing User, Notification, and Message concerns intermixed inside the Navigation component](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-a8fa-7e19-ada2-2a96117c29b5-smells-in-react-apps/frame-0034.webp)
:::

This can make it a bit hard to navigate the code. If we want to look for the code related to the notification, we have to jump and skip over a lot of unrelated code.

### [19:21] Real-world example: Bemuse's options panel

Let's see a real-world example. This is the options panel from my project [bemuse](https://github.com/bemusic/bemuse). I need to add a new option here. This is the existing code — don't worry about it. But to implement this, here's where I need to add the code: the first one there, the second one in the propTypes there, and I have to jump down 80 lines to add new code here.

:::figure[[20:03] Bemuse's Player Settings: adding one option means editing places 80 lines apart.]{.framed}
![Slide showing the bemuse Player Settings panel next to its code, with annotations marking where a new option must be added](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221cd-4790-744c-ae88-0f4ccb5869a3-smells-in-react-apps/frame-2003.webp)
:::

Seeing this, I start to think: as I add more options, what would happen? These parts would spread even more apart, and I have to scroll up and down a lot more to implement more options in the future. Some cohesion is lost here.

You can tell that when you code, when you need to do something simple, you have to jump up and down a lot — or maybe you have to go between different files, or even sometimes different repositories. You can also smell this when reviewing a PR: when you start to notice "I read this piece of code, but I don't understand it — I have to jump down and jump up and down and up again to fully understand a particular feature."

### [20:30] Files organized by type

This can also happen when files are organized by types. In this example, if I want to implement a new feature, I have to change six files.

:::figure[[20:45] Files organized by type: `components/scoreboard/` for the view, `modules/scoreboard/` for actions, reducer, and selectors.]{.framed}
![Slide showing a file tree split into components/scoreboard and modules/scoreboard with actions, reducer, selectors](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-b20b-74f9-8ea6-0eaaefb90bd3-smells-in-react-apps/frame-0036.webp)
:::

While grouping files this way can make the app's architecture more obvious — it's obvious we have entities, interactors, IO, and UI here —

:::figure[[21:08] Grouping by architectural role: `entities/`, `interactors/`, `io/`, `ui/`.]{.framed}
![Slide showing a file tree grouped into entities, interactors, io, and ui folders](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-b4dc-7601-825d-436eec5587d7-smells-in-react-apps/frame-0037.webp)
:::

in a small project like bemuse, I would say this is a pretty good way to structure. But once you have like 200 files of each type, this approach doesn't scale very well for us.

### [21:23] Aiming for functional cohesion

So what we can do is we can try to aim for **functional cohesion**: we try to group things by the purpose of the code, instead of grouping by responsibility — not "I'm going to select data from the store, I'm going to dispatch," but "this part is for messages, this part is for notifications." Let's do that.

:::figure[[21:23] “Let's try aiming for functional cohesion instead of logical cohesion.”]{.framed}
![Slide reading: Let's try aiming for functional cohesion instead of logical cohesion](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-b7d1-7315-bc93-f712b1a74317-smells-in-react-apps/frame-0038.webp)
:::

Coming back to our code, here's the Navigation component. First, I'm going to remove stuff not directly related to navigation. This one is gone, propTypes gone, and the rendering logic that has to do with user, message, notification — I replace them with specialized components here.

:::figure[[22:10] Navigation now renders specialized components: `<NotificationsNavItem />`, `<MessagesNavItem />`, `<LoginLogoutNavItem />`.]{.framed}
![Slide showing the Navigation render method using NotificationsNavItem, MessagesNavItem, and LoginLogoutNavItem](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-ba9a-734a-910d-f31bb4f28d36-smells-in-react-apps/frame-0039.webp)
:::

### [22:27] Delegating the rendering logic

These specialized components are smart in a way: the login/logout nav item, for example, would know how to figure out the current authentication state on its own and render the right thing. So let's now look at it. Again, we connect to the Redux store, we select some data, we bind the action creators, and here's our rendering logic. That's pretty simple, and this looks pretty good, because now most of the code is concerned with authentication and the current user — except for these two lines which render the nav item. They are still concerned with the navigation, right?

So we are losing a bit of cohesion here again, because if in the future we need to replace the nav item component with something else, we need to jump from the navigation component at the top down to the other components that render the nav item.

What can we do here? Well, we can delegate the rendering logic. Instead of hard-coding the rendering logic here, we let the user of this component specify its own rendering logic as a function.

:::figure[[23:32] Delegating rendering: the component calls `props.renderLoggedIn` / `props.renderLoggedOut`. It is only concerned about the current user and authentication — not about how to render it.]{.framed}
![Slide showing the component calling props.renderLoggedIn and props.renderLoggedOut, with both calls highlighted](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221cd-4d00-7b2f-9707-49087a58db80-smells-in-react-apps/frame-2332.webp)
:::

I'm going to add some propTypes to make it more clear. Now this component is only concerned about the current user and their authentication state. It's no longer concerned about how to render it — that belongs to someone else now. So this component is no longer related to navigation; it's just authentication, so I'll just name it Auth.

By doing it this way, the Auth component can be reused in other parts of the app, such as maybe displaying some kind of content only when the user is logged in. By the way, this technique that we delegate the rendering logic to the users of the component is now officially known as [render props](https://reactjs.org/docs/render-props.html), and just a few weeks ago, this got into the official React documentation.

:::figure[[24:31] The `Auth` component — an instance of the “render props” pattern.]{.framed}
![Slide labeling the Auth connect component as the Render props pattern](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-c07c-7594-95fe-104118d0dc2a-smells-in-react-apps/frame-0041.webp)
:::

### [24:31] Grouping the nav items with Auth

Let's come back to our Navigation component. At the bottom, instead of using a specialized component — thus moving the nav item down to other parts of the code — we can use the Auth component here and specify how to render when the user is logged out and logged in accordingly.

:::figure[[25:00] Navigation uses `<Auth renderLoggedOut={…} renderLoggedIn={…} />`; the nav items stay grouped in Navigation.]{.framed}
![Slide showing the Navigation JSX using Auth with renderLoggedOut and renderLoggedIn functions returning NavItems, plus Auth propTypes overlay](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-c372-7915-851d-ddd621de14c8-smells-in-react-apps/frame-0042.webp)
:::

Now you can see all the nav items are grouped here. All we have left to do is change the notifications and messages to use the same pattern. Then all the nav items are going to be grouped in the Navigation component.

### [25:13] Data connector components

Finally, the Auth component here — if we look at it, the objective of this component is to connect the user interface, which is here (the navigation bar, but it can be something else as I said), to the data source, which is here (the current authentication state).

:::figure[[25:35] The objective of Auth: connect the UI to the data source.]{.framed}
![Slide showing the Auth component with a green box: Objective — connect UI to data source](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-c666-760d-98df-25490e65d9b3-smells-in-react-apps/frame-0043.webp)
:::

At Taskworld, we call this kind of component a **data connector component**.

To recap: once a component grows bigger, it can be hard to maintain. If we try to split the component in the most obvious way — maybe doing something like this, separating the logic part from the view part — this can lead to the code losing its cohesion, especially when one part would not make sense without the other.

:::figure[[25:50] The obvious split — NavigationContainer (logic) vs. NavigationView (presentation) — can lose cohesion.]{.framed}
![Diagram showing NavigationContainer split from NavigationView](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-ca95-7106-ac9d-fb26e7f37876-smells-in-react-apps/frame-0044.webp)
:::

We can try to split the code by the functional goals that it's trying to achieve. And if we do this right, it's easier to make these components reusable in other parts of the app.

### [26:20] Conclusion: review for smells

In conclusion: in code reviews, we usually review code for consistency, for readability, and for logical correctness. These qualities are relatively simpler to review. But design smells are quite subtle, and it's pretty easy to see the code as correct but miss the subtle design issue — unless we are aware of them and actively look for them.

:::figure[[26:45] What we review code for: consistency, readability, logical correctness — and smells.]{.framed}
![Slide listing what we review code for: consistency, readability, logical correctness, and smells](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-cd73-75e4-b327-39048561c8df-smells-in-react-apps/frame-0045.webp)
:::

To build maintainable software, I encourage everyone to develop the sense of code smells and be mindful of them. Today I shared two kinds of smells, and these are the kinds of smells that I encountered most in my professional coding.

I don't know of any ways that we can detect these smells automatically, especially when it's concerned with naming. We can check that we are doing camelCase, right? But we cannot check automatically whether this component should know about the other component. Some human expert is required here.

So when writing and reviewing code, I would like to encourage you to look for this kind of smell — and other smells as you can find on the web — and take note of them.

### [28:00] Not all smells are bad

Last but not least, not all smells are bad. For example, duplicated code is a well-known code smell, but duplicated code can sometimes be easier to read than code that's not duplicated, because duplicated code is more explicit and contains less abstraction. Once you increase the level of abstraction, it can be harder to see what's going on.

:::figure[[28:20] “Not all smells are bad. Example: duplicated code can sometimes be easier to read.”]{.framed}
![Slide reading: Not all smells are bad — duplicated code can sometimes be easier to read](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-d05a-73a5-8662-e1d66ea91b32-smells-in-react-apps/frame-0046.webp)
:::

And also, that's why I duplicate all my slides instead of using animations, and end up with more than 200 slides here.

### [28:41] Everything is a trade-off

In the end, everything is a trade-off.

:::figure[[28:41] “Everything is a trade-off.”]{.framed}
![Slide reading: Everything is a trade-off](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-d5a2-735b-a070-08fbe85967c7-smells-in-react-apps/frame-0047.webp)
:::

By making your modules smaller, you're going to have more modules. By reducing the amount of code you have to maintain, you are increasing third-party dependencies. We have to make a lot of choices when developing software. And to see if we have made the right trade-off, look for feedback from other developers. After all, we make code maintainable so that other people can maintain it. So let's look for their feedback.

:::figure[[29:10] “Look for feedback.”]{.framed}
![Slide reading: Look for feedback](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/28/01a221b6-d885-7ae1-983f-27b8b70b02fe-smells-in-react-apps/frame-0048.webp)
:::

### [29:17] Thank you

That's all I want to share today. Thank you, everyone, for listening.
