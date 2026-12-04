---
title: Race Conditions in JS Apps
public: true
created: 2019-06-16
description: >-
  A talk about race conditions in JavaScript, showing how easy it is to create
  one, and how to deal with them. Based on experience building a real-time
  collaborative app. Presented at JSConf.Asia 2019.
aliases:
  - race-conditions-in-js-apps
updates:
  - date: 2026-12-04
    description: Talk transcript added
---

# Race Conditions in JS Apps

:::lead
It’s easy to create race conditions in JavaScript if you’re not careful.
:::

::youtube[DWZj56qUNfs]

This talk is about dealing with common kinds of race conditions based on my experience working on a real-time collaborative app.

Presented at [JSConf.Asia 2019](https://2019.jsconf.asia/).

## Talk proposals

This is the CFP submission.

> **Topic:** Race conditions in JavaScript apps
>
> JavaScript apps have to deal with a lot of asynchronous operations, especially real-time collaborative apps. I work at Taskworld, and we build a real-time collaborative app.
>
> The race conditions are often overlooked, leading to data inconsistency problems. The goal of this talk is to help developers to not forget to handle race conditions. It does this by: (1) showing examples of simple race condition problems along with simple solutions to these problems; and (2) showing a series of complex scenarios that our app has to deal with.
>
> To my knowledge these complexities are never mentioned any tutorial, and these complications only appear when we scale our product to more customers.
>
> I talked with 3 groups of people about this story. They all found the examples to be intriguing and said that they’ve “never thought a CRUD app has to be this complex.”
>
> As a result, I hope the audience will gain an appreciation of race conditions in real-world apps. I hope this talk will remind them to always handle race condition whenever they write an async function. I hope this talk can serve as a reference to future developers.
>
> This talk is not specific to any framework, library, or language. I believe it can benefit the whole developer community, not just JS.

## Original talk sketch

I wrote the following talk sketch before crafting the CFP above. I did not sent this in the CFP submission.

<blockquote>

**Intro**

- Some time ago, a friend asked me: “Is it hard to handle race conditions in JavaScript?”

  - I answered “No. It’s easy. You just don’t forget to deal with them. Then it’s easy.”

**Example 1**

- Let’s look at example.
- Example: Latest result overwritten by earlier requests that responds slowly.
  - Scenario: Tab bar that loads content via Ajax.
  - Solution A:
    - Cancel previous request. e.g. `cancelPreviousRequest()` mutable function.

**Example 2**

- Example: An autocompletion bar
  - Solution A:
    - Same as previous
  - Solution B (monotonically increasing display):
    - Assign an increasing request ID to each request. Display the result if its request ID is higher than the one currently displayed.

**As you can see**

- Whenever you make an asynchronous call, there is a potential for race condition.
- They can be solved using a simple technique.
- That’s why I said “You just don’t forget to deal with them. Then it’s easy.”
- The next time you see an asynchronous call, I want you to remember this talk.
- 💡 Talk about Rx

**Example 3**

- Example: Taskworld CRUD operations
  - 💡 As we grow, serving many customers, we start getting reports about “inconsistent data”
  - Optimistic updates: What to do when API call is rejected?
  - Storing previous results in order to revert
    - What if there are concurrent changes?
    - What if before the rejection, someone else change the data?
  - Operation queue
    - Keep a queue of pending operations
    - If connection is down, queue is paused.
  - Let’s say, if the connection is down, but the user makes a change, and then closes their browser before the connection restored?
    - Persist the queue contents
  - A user can open multiple tabs which shares the same queue storage.
    - Must make sure that queue contents are stay in sync.
    - But which tab will process the queue?
      - Must designate a tab.
        - Each tab: If no one is going to work on it, I will volunteer.
          - Race condition concerning the shared storage.
          - Job ownership confirmation.
    - What if the tab is closed while processing the queue?
      - Other tabs must pick up the unfinished job and resume the queue.
        - Must keep the timestamp.

</blockquote>

## Talk Transcript

### [00:00] Introduction and Talk Overview

Okay, let's begin. Good morning, everyone. Today I'm going to talk about race conditions in JavaScript apps. While the title of this talk is about race conditions, today I'm going to talk about other things as well—maybe other edge cases that are not strictly race conditions, but you may encounter them when you write asynchronous code.

### [00:44] How This Talk Came to Be

:::figure[[00:45] Title slide for "Race Conditions in JS apps" at JSConf.Asia 2019.]{.framed}
![Title slide: Race Conditions in JS apps, JSConf.Asia 2019, Thai Pangsakulyanont](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-1547-777c-a460-6f9874be70fa-race-conditions-in-js-apps/frame-0001.webp)
:::

Before I begin the talk, I would like to share a bit of a story about how this talk came to be. I first got the idea for this talk one day when I went to a local meetup in Thailand. After the talks were done, it was networking time, and my friend approached me and asked, "Hey Thai, is it hard to deal with race conditions in JavaScript?"

I answered, "Well, it's actually pretty easy. You just…don't forget about them."

He gave me a bit of a confused look, and I was like, "Hey, I'm totally serious here! Let me show you a couple of examples." So I took out my laptop and started coding, showing him some examples, and before long it turned into a really deep discussion.

:::figure[[01:48] Jame, who inspired the talk after their meetup discussion.]{.framed}
![Photo of Jame with caption: You could have turned this into a full talk!](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-1dde-7018-aa74-9d05d51ceb5c-race-conditions-in-js-apps/frame-0003.webp)
:::

After that discussion, my friend told me, "Whoa, this could have been a full talk! Why don't you make a talk out of it and submit it to JSConf or something?" So here I am, and a big shout-out goes to Jame for giving me the inspiration for this talk—he's with us here as well. Next time you have a deep technical discussion, maybe you can tell your friend to consider submitting a talk.

This makes it my second time speaking here at [JSConf.Asia](https://2019.jsconf.asia/), so big thanks to Thomas and all the organizers involved in running this conference. It's really great, and thank you for having me once again.

### [02:28] Speaker Introduction

:::figure[[02:29] Overview of the two stories covered in this talk.]{.framed}
![Overview slide showing thumbnails for the 2 stories in the talk](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-20a7-7fdc-bbea-d9adf6fc20e5-race-conditions-in-js-apps/frame-0004.webp)
:::

Today I'm going to show you two stories from my experience dealing with race conditions and related issues, so I hope you can learn something out of these stories as I did.

:::figure[[02:54] Speaker introduction: Thai Pangsakulyanont (@dtinth), Front-end architect at Taskworld.]{.framed}
![Speaker introduction slide: Thai Pangsakulyanont @dtinth, Front-end architect @taskworld](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-239e-7605-8008-dc3a8f67be61-race-conditions-in-js-apps/frame-0005.webp)
:::

By the way, my name is Thai and I'm from Thailand. My Twitter handle is [@dtinth](https://github.com/dtinth), and if you have any feedback about this talk, please send it to me—I would really appreciate it. I'm currently working at [Taskworld](https://taskworld.com/project-management) as a front-end architect, and I'll get back to that later.

### [03:00] Story 1: Building an Instant Search Box

Now here comes the first story, and this story involves a little search box. In this search box, as I type a keyword, it's going to show the search results.

:::figure[[03:07] Instant search box demo showing results for "react".]{.framed}
![Instant search box UI displaying search results for react](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-2910-7e86-886d-b3f4e96fc77f-race-conditions-in-js-apps/frame-0006.webp)
:::

It shows the results instantly, so I don't have to press Enter or anything—it's like Google's autosuggest. Let's build this real quick.

:::figure[[03:32] HTML markup for the search box component.]{.framed}
![HTML markup for the search box using section, input, ul, and li elements](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-2c28-754a-9b76-9c749d91d21f-race-conditions-in-js-apps/frame-0007.webp)
:::

First, we need the markup. Here I'm going to use a `<section>` for the wrapper, then an `<input>` box right there, and then a `<ul>` list containing the results. That's all the markup we need.

Next, we're going to add some interactivity, and for that, I'm going to use [Vue.js](https://vuejs.org/).

:::figure[[04:11] Binding the Vue.js data model to the DOM using v-model and v-for.]{.framed}
![Vue.js data model and template binding with v-model and v-for](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-3148-75c2-8ef2-c1c6ac0e9686-race-conditions-in-js-apps/frame-0008.webp)
:::

Let's start with the data model for our state. First, we need to store the search query (`text`) that the user types, and we can bind that to the input box using the `v-model` directive. Then we also need to store the search `results` to be displayed in the list, and to do that we can use the `v-for` directive for the binding. Finally, we bind the content of each result (`result.name` and `result.description`) into the respective elements. Now the data and the DOM are kept in sync.

:::figure[[04:45] Watching changes to text and awaiting the asynchronous search function.]{.framed}
![Vue.js watch handler calling async search(value) and assigning this.results](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-3421-7787-86b2-decd99204412-race-conditions-in-js-apps/frame-0009.webp)
:::

When the user enters the text query into the input field, it's going to update `text`. We can watch for when it changes, and when it changes, we perform an asynchronous query by calling the `search(value)` function. It returns a promise, so we have to `await` it. Once the result arrives, we save it into the state (`this.results = results`), which will be displayed in the user interface.

So there we have it—let's see how it goes.

### [04:47] The Out-of-Order Response Bug

Okay, I'm going to type in "react"—I don't know why, but okay.

:::figure[[04:55] Typing "react" unexpectedly displays unrelated results (.bashrc, .vimrc).]{.framed}
![Search box showing unrelated results like .bashrc and .vimrc for the query react](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-36f2-715f-a98b-9f01407bcc63-race-conditions-in-js-apps/frame-0010.webp)
:::

The results show up, and that's good, but it seems that the results I see here don't have anything to do with React. So what's going on here?

Let's try again, but this time I built an operations inspector on the right so that we can see what's going on.

:::figure[[05:25] The operations inspector reveals that the earlier request for "r" finished last and overwrote the results.]{.framed}
![Operations inspector showing Search for 'r' finishing after Search for 'react' and overwriting the DOM](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-39f2-7451-88f0-bf6989b45896-race-conditions-in-js-apps/frame-0011.webp)
:::

You can see here that the result I want to see is overwritten by the result of the request that I made earlier, which finished later—so it overwrites the DOM. This kind of makes sense, because the shorter the query, maybe it returns more results and takes longer to load. You cannot depend on the order of the requests to correspond to the order of the responses.

:::figure[[05:47] Async functions act like concurrent threads sharing mutable DOM state.]{.framed}
![Slide titled Shared mutable state over the operations inspector](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-3caa-750d-afd3-342d21558cff-race-conditions-in-js-apps/frame-0012.webp)
:::

You can think of an `async` function as a function that spawns a thread, and the DOM here is shared mutable state. When dealing with shared mutable state, we have to be careful.

### [06:04] Attempt 1: Debouncing

Let's come back to this code. When we face a problem like this, one of the common approaches I see very often is to do a debounce.

:::figure[[06:24] Attempt 1: Adding a 300ms debounce around the search call.]{.framed}
![Code adding a 300ms debounce using clearTimeout and setTimeout](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-3f78-7f74-b72a-43ecafafef65-race-conditions-in-js-apps/frame-0013.webp)
:::

What I mean by debouncing is that instead of doing the search right away, we're going to wait a bit until the user has finished typing. After that period of inactivity, we do the search as usual. Let's try it.

Okay, it seems to work, because now it only performs a single request—there are no more competing requests.

:::figure[[06:45] Debouncing still fails when typing "r", pausing briefly, and then typing "eact".]{.framed}
![Operations inspector showing Search for 'r' still racing with Search for 'react' despite debounce](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-447c-753a-8374-f89d0a2d9e62-race-conditions-in-js-apps/frame-0014.webp)
:::

But even with the debounce, it still doesn't guarantee the order of the responses. I could do something like this—type "r", pause, and then type "eact"—and we're back to the same problem.

### [07:12] Attempt 2: Tracking the Latest Request ID

Let's step back and look at this code again. The real problem here is that while we are `await`ing for the result to arrive, I could have triggered another search. In that case, when the result does arrive, it might not make sense to use it anymore because I have already triggered another search.

Let's fix this, but first I'm going to get rid of the debounce because it didn't work.

:::figure[[07:36] Attempt 2: Assigning each request an ID and discarding responses that are not the latest.]{.framed}
![Code tracking nextRequestId and latestRequestId and returning early if requestId !== this.latestRequestId](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-478d-7f89-bc99-6d789a2cc1a1-race-conditions-in-js-apps/frame-0015.webp)
:::

Instead, I'm going to generate a unique ID for each request (`const requestId = this.nextRequestId++`), then keep track of the `latestRequestId`. After we `await`, `this.latestRequestId` could have changed, so we compare: if the `requestId` we are holding onto doesn't correspond to the latest request, we'll just discard the result (`if (requestId !== this.latestRequestId) return`).

:::figure[[07:49] Fast typing works with latestRequestId, as earlier responses are discarded.]{.framed}
![Operations inspector showing fast typing working properly with latestRequestId](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-4a53-7389-819a-9f9c1f0424d1-race-conditions-in-js-apps/frame-0016.webp)
:::

Let's see. Okay, now it works—because we only care about the result of the latest request, other responses got discarded.

:::figure[[08:19] When typing slowly, every interim result is discarded until typing stops.]{.framed}
![Operations inspector showing no interim results displayed while typing slowly](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-4d06-7880-a6c1-5edd76b49d95-race-conditions-in-js-apps/frame-0017.webp)
:::

But here, now I am searching really slowly, and you can see that until I finish typing, I get no feedback whatsoever from the search box. That makes me feel that the search box is a bit unresponsive, because before the result could arrive, I typed another letter, so it discarded the interim result.

### [08:27] Attempt 3: Tracking the Displayed Request ID

:::figure[[08:36] Google's autocomplete still displays interim results even when lagging behind by several characters.]{.framed}
![Google search autocomplete showing suggestions while lagging behind typed characters](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-55f7-7b30-8b4e-bf3773b20205-race-conditions-in-js-apps/frame-0018.webp)
:::

If we compare that to Google, even on a very slow internet connection, I still get results as I type, even if it lags behind by several characters. It's clear that they are not totally disregarding results that are not the latest.

So I think we can do better. Instead of discarding any result that doesn't correspond to the latest request, what if we only discard the result that arrived out of order?

:::figure[[08:57] Attempt 3: Tracking displayedRequestId to only discard out-of-order responses.]{.framed}
![Code tracking displayedRequestId and discarding only when requestId is less than displayedRequestId](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-58a2-70ca-aa82-fe9e49049532-race-conditions-in-js-apps/frame-0019.webp)
:::

We can track `displayedRequestId` and check `if (requestId < this.displayedRequestId) return`, then update `this.displayedRequestId = requestId`.

:::figure[[09:19] The search box now displays interim results smoothly while preventing out-of-order overwrites.]{.framed}
![Operations inspector showing smooth interim results with displayedRequestId](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-5b84-7fdf-ae40-d3ccb246d316-race-conditions-in-js-apps/frame-0020.webp)
:::

Let's see. Okay, now it seems to work, and you can see here that I get the results I want even before I finish typing. So yeah, you can see that this humble little search box took me three attempts until I could get it right.

### [09:24] Story 1 Takeaway: Beware of `await`

That brings me to the first takeaway for this first story, which is to always remember about potential race conditions whenever you see an `await` call. Each time you see an `await`, think about what else could happen while awaiting, and also think about whether or not it makes sense to use the result after the `await`.

### [09:54] Story 2: Optimistic Updates in a Collaborative App

All right, that's the first story. We're going to continue with the second story, and this story comes from my experience working at [Taskworld](https://taskworld.com/project-management), which is a real-time collaborative project management app—and that's important, you'll see why.

:::figure[[10:03] Taskworld, a real-time collaborative project management application.]{.framed}
![Taskworld app screenshot: Realtime collaborative project management app](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-6353-75fe-92ab-364c8ed42ef7-race-conditions-in-js-apps/frame-0022.webp)
:::

The story happened when we built the app in its early days, when we were just starting out—it happened about two to three years ago—and it has to do with something called optimistic updates.

:::figure[[10:33] Dragging a task on a Kanban board should feel immediate rather than showing a loading state.]{.framed}
![Kanban board diagram showing Task C being dragged from List A to List B](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-664a-7810-a961-fec3b7265287-race-conditions-in-js-apps/frame-0023.webp)
:::

For example, our app provides a Kanban board, and suppose that you drag a task from one list to the other. You wouldn't expect the task to go into a loading state, right? No, you expect the task to just snap right into the new list.

And that's what an optimistic update is. The basic idea is that we update the UI first, in anticipation that the request will complete successfully, while we synchronize the change with the server in the background. Having this kind of experience—optimistic updates—is really important for collaborative applications.

:::figure[[11:25] Deriving the React UI from the Redux data model in an optimistic update flow.]{.framed}
![Slide showing optimistic update flow in React and Redux: Update data model -> UI, then send request to server](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-6915-7261-9cb3-a0bd42ccd51f-race-conditions-in-js-apps/frame-0024.webp)
:::

Our app uses [React](https://react.dev/), and when we use React, we like to derive our user interface from the underlying data model—in this case, the state in a [Redux](https://redux.js.org/) store. In order to preserve the unidirectional data flow, we update the data model instead and let it flow into the UI.

For this example, moving a task is a bit of a complex operation because it involves both a task and the list. So instead, I'm going to focus on something simpler, such as renaming a task.

:::figure[[12:25] Initial renameTask implementation using optimistic updates.]{.framed}
![Code for renameTask updating the data model first and calling api('task.update') inside a try/catch block](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-a19b-7568-afe6-d6464c7e2e9d-race-conditions-in-js-apps/frame-0025.webp)
:::

When I hit Enter here, it's going to trigger an event handler and call a function `renameTask(taskId, title)`, which is our action. Following this basic pattern, we update the data model first (`model.updateTask(taskId, { title })`), and that's going to cause the data model to flow into the user interface. Then we make the API call (`await api('task.update', { taskId, title })`) to synchronize with the back end. Because sometimes the internet connection may not be stable or something weird is going on with the API, we use a `try/catch` to display an error message just for good measure.

And that's it—that's how we implemented basic optimistic updates.

:::figure[[12:37] Many operations across the application followed this same optimistic update pattern.]{.framed}
![List of task and checklist operations all following the two-step optimistic update pattern](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-a486-7aac-81d9-c5653c1514ac-race-conditions-in-js-apps/frame-0026.webp)
:::

For most of the operations in our app, we wrote code following this basic pattern. This worked really well and gave us a really great experience—as long as nothing went wrong. It worked well in the early days when we were just starting out and our focus was to figure out how we could make a project management tool that our customers would like to use.

### [13:08] When Optimism Goes Wrong: Desyncs and Data Loss

However, as we got more customers, we started getting reports such as:

:::figure[[13:35] Customer reports of out-of-sync screens and lost work.]{.framed}
![Customer bug reports describing screen inconsistencies and lost comments](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-a72d-7e51-abc4-7df67a0d9e03-race-conditions-in-js-apps/frame-0027.webp)
:::

- *"Our screens are displaying different things!"* — they became inconsistent.
- Or something more severe, such as: *"Yesterday I spent 5 minutes writing a comment, but the other person didn't receive it. And today when I came back to the app, it was gone!"* — *"My work is lost!"*

The comment never got sent, but the app acted as if it was already sent, so work was lost. That's pretty serious, I think.

:::figure[[14:12] Two major flaws in the original implementation: no state revert and no retry.]{.framed}
![Annotations on renameTask pointing out State not reverted and No retry](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-a9eb-70c2-896d-3bc8d487954c-race-conditions-in-js-apps/frame-0028.webp)
:::

We came back to our code, and it became clear that our implementation of optimistic updates was indeed _too optimistic_.

There's no room for anything to go wrong here, and when it does—for example, if this API call fails—first, we didn't revert our data model back to the previous state, so each client goes its own way and becomes totally out of sync. Second, we also didn't retry the request. This is really bad, because we tried so hard and put in a lot of effort to craft a great experience that the customer would want to use, and now we're just throwing their data away. That's not what we want for our users, but well, that was what we implemented.

At that time, we incorrectly assumed that building a single-page, real-time, collaborative task management app was just like building CRUD apps—Create, Read, Update, Delete—that's mostly what it does, so it should be as simple as an old-school multi-page application, right? Because that's what we know and that's what we're familiar with.

:::figure[[15:05] In a traditional server-rendered framework like Ruby on Rails, creating a record is straightforward.]{.framed}
![Ruby on Rails controller create action example](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-acdf-73d4-9a27-99782051a835-race-conditions-in-js-apps/frame-0029.webp)
:::

If you write [Ruby on Rails](https://rubyonrails.org/), doing a create action is just as simple as that. So it's supposed to be simple, right? Well, maybe not really, and now we were facing the consequences.

We had to fix it, and that meant we had to go back and fix all of these operations that we had implemented so far as well.

### [15:31] Shifting Goals: Eventual Consistency and Preventing Data Loss

So our goals shifted. Data loss is a serious problem.

- First, to fix that, we need to try to achieve eventual consistency—that means everyone will eventually see the same thing on their screen, which I call the "ground truth," without having to press refresh.
- Second, we want to prevent data loss as much as we can.

Let's first talk about the first goal. Coming back to `renameTask`, recall the previous part where I said when the API call fails we didn't revert the state. Maybe that's quite easy to fix, right?

:::figure[[16:20] A naive fix: storing previousTitle and reverting it in the catch block.]{.framed}
![Code saving previousTitle before updating and reverting on failure](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-b26d-7a53-adc4-9034a02be5e1-race-conditions-in-js-apps/frame-0031.webp)
:::

We just store `previousTitle`, and when there's an error, we just revert. That would work... or would it?

:::figure[[16:43] Concurrent edits during await invalidate the stored previousTitle and cause a desync.]{.framed}
![Diagram showing that someone else may rename the task during await, making previousTitle invalid and causing a desync](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-b550-70ca-b667-9928d68dce04-race-conditions-in-js-apps/frame-0032.webp)
:::

As we learned from our first story, you see an `await`, and anything could happen here—especially in a real-time app. For example, someone else may successfully update this task while we are awaiting here, and that means the `previousTitle` that we stored will no longer be valid and we cannot use it anymore.

:::figure[[16:53] Patching edge cases with real-time subscriptions quickly spirals in complexity.]{.framed}
![Complex workaround subscribing to realtime taskUpdated events during the API call](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-b802-763a-9b68-1a69812ea19c-race-conditions-in-js-apps/frame-0033.webp)
:::

The more edge cases we tried to solve, the more they seemed to come up. And what about more complex operations, such as moving a task between lists? How complex would our code be if we were to handle all the edge cases in all of these operations? Or is there something fundamentally wrong with the way we are writing code?

### [17:15] Separating Ground Truth from Pending Operations

So I took another step back and thought about the way we were approaching optimistic updates. Then I realized that if we want to have eventual consistency, we must try to stick with the ground truth.

:::figure[[17:32] Definition of "ground truth" as the latest state acknowledged by the back end.]{.framed}
![Definition slide: ground truth is the latest state as received from, or acknowledged by the backend](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-baae-7230-a42d-ed3c3eeed14c-race-conditions-in-js-apps/frame-0034.webp)
:::

I define "ground truth" as the latest state that we receive from, or that was acknowledged by, the back end. Each time we update the model optimistically, we are moving away from that ground truth. Considering that everything else may be going on and happening all around, that makes it harder to ever come back to it. So maybe we should leave that data model alone and not update it optimistically.

But then, how would we implement an optimistic UI? Then we figured something out.

:::figure[[18:48] Computing a projected task on the fly by overlaying pending operations onto the ground-truth model.]{.framed}
![Architecture diagram combining Tasks data model and Pending operations data model into a Projected task](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-bd43-7b62-b32e-786db098e1e8-race-conditions-in-js-apps/frame-0035.webp)
:::

What if we had a separate data model representing a list of pending operations? Instead of optimistically updating the data model directly, we just add the change to the list of pending operations, and when it's done, we remove it. When we render the UI, we overlay the pending change on top of what's inside the model—essentially computing a "projected" optimistic version of the task on the fly in our components.

:::figure[[19:06] When an operation succeeds, the ground truth updates and the pending operation is removed seamlessly.]{.framed}
![Diagram showing ground truth updated to Task ZZZ and pending operation removed seamlessly](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-bff1-7187-8e43-c558a92754f7-race-conditions-in-js-apps/frame-0036.webp)
:::

That works because if the operation fails, the data model was left alone and the UI reverts back. But if the operation succeeds, the ground truth gets updated first, then the operation is removed from the list—and from the UI's perspective, nothing changed. Now we have a sane data model that allows us to do optimistic updates without driving us insane.

### [19:25] Sequencing Dependent Operations with an Operation Queue

Now let's consider a case where I just created a task.

:::figure[[19:52] Assigning a user immediately after creating a task fails if task.create hasn't finished on the back end.]{.framed}
![Timeline showing task.create in flight while task.assign fails with a red X](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-c2b1-734f-8a7a-cd48d7d05680-race-conditions-in-js-apps/frame-0037.webp)
:::

The blue bar represents the time it takes for the operation to complete. Since we have optimistic updates, I see the task appear right away, and that means I can also interact with it. So let's say I immediately assign someone to that task. In this case, the `task.assign` API call would fail, because at this time the task doesn't exist in the back end yet. That will lead to data loss, and we don't want that.

:::figure[[20:13] Sequencing operations ensures task.create completes before task.assign runs.]{.framed}
![Timeline showing task.assign waiting until task.create completes before running](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-c5b8-7e70-985b-0343d38a1bfc-race-conditions-in-js-apps/frame-0038.webp)
:::

That means we need to wait until the previous operation completes first before we can work on the subsequent operation. Essentially, we have to sequence our operations into an operation queue.

:::figure[[20:30] With an operation queue, renameTask simplifies to pushing an operation onto opQueue.]{.framed}
![Simplified renameTask function pushing task.update to opQueue](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-cada-7574-bd20-b7cadbf17b62-race-conditions-in-js-apps/frame-0039.webp)
:::

With the operation queue implemented, the action code now looks like `opQueue.push('task.update', { taskId, title })`—even simpler than the first version we came up with—and we just let the queue do its thing. Now all of our write operations can be fixed by making them write to the queue instead of calling the API directly, and we update the UI to compute the projected state by reading from that queue.

Because the operations are now sequenced and managed by the queue, it can also take care of retrying failed requests, which helps us deal with data loss.

### [21:14] Persistence, Multiple Tabs, and Leader Election

We haven't covered all the edge cases yet, and preventing further data loss from here is a matter of asking a series of "what if" questions.

:::figure[[21:34] Handling browser close: warning dialogs aren't enough on mobile, so we persist the queue to client storage.]{.framed}
![What if the user closes the browser while the queue is still running? Leave site dialog vs persisting queue to client storage](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-cd94-76f3-bf25-7ae74e941b7b-race-conditions-in-js-apps/frame-0040.webp)
:::

For example: *What if the user closes the browser while the queue is still running?* We can try to prevent the user from quitting the browser with a "Leave site?" confirmation dialog, or we can persist the contents of the queue into client-side storage so that it can be resumed afterward. Or we can do both. However, our users may be using our app from a mobile device where a confirmation dialog might not be practical, so we decided to save the queue to client storage as well. That also gave us a bonus building block if we ever want to make our app work offline in the future, as progressive web apps become more popular.

:::figure[[22:35] Multiple open tabs turn persisted queue storage into shared mutable state.]{.framed}
![Multiple browser tabs all connected to shared Queue Storage in local storage](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-d04c-74bb-8207-90c66740d4a5-race-conditions-in-js-apps/frame-0041.webp)
:::

But then a user may be running our app in multiple tabs. Before we decided to persist the queue, there was no problem because each tab had its own queue. Now that the queue is persistent, it becomes shared mutable state. If every tab runs the queue at the same time, bad things are going to happen. There can only be one tab that runs this queue—but which one?

:::figure[[23:10] Shared Web Workers and Service Workers could manage the queue, unless you must support IE11.]{.framed}
![Options listed: Shared Web Workers, Service Workers, and Internet Explorer 11 users](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-d2f3-74a3-a5e0-a1cfc7848ef1-race-conditions-in-js-apps/frame-0042.webp)
:::

With modern web technology, we have [Shared Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker) and [Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API), so maybe we wouldn't need any tab to run it at all—we could just do it in the workers. But at the time, we also had Internet Explorer 11 users, so we couldn't use the workers yet. We had to make it so that any tab can work on the queue if and only if no other tabs are working on it.

But since client-side storage can be asynchronous, more than one tab might look at the queue, see that no one is running it, and both decide to work on it. So who wins?

:::figure[[24:14] Leader election and periodic heartbeats stored in localStorage coordinate which tab owns the queue.]{.framed}
![Heartbeat diagram showing Tab 2 writing 'Tab 2 is working and I'm alive' to localStorage](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-d5b7-7b18-b31e-5894f8a57a9c-race-conditions-in-js-apps/frame-0043.webp)
:::

There can be only one tab working on the queue—that's a hard requirement, otherwise bad things happen. So we use shared client-side storage and have each tab write its own ID to this storage. After a short wait, we read it back, and the latest tab to write wins. The winning tab periodically reports its status to the shared storage so that other tabs know someone is taking care of the queue and is still alive.

:::figure[[25:03] Handling the edge case where a sleeping tab wakes up after another tab has taken over.]{.framed}
![Failover edge case where Tab 2 wakes up after Tab 1 has already taken over the queue](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-d87a-7544-8ff0-04c7f8ba00bf-race-conditions-in-js-apps/frame-0044.webp)
:::

What if that tab somehow disappeared—maybe the user closed it or it crashed? We set up a timeout (for example, 10 seconds) so that other tabs can decide that the original tab is gone and take over the work. And what if the tab that disappeared didn't actually go away—it just slept (e.g., throttled in the background) and came back? We also have to handle the case where the queue has been taken away from a tab that wasn't actually dead.

As you can see, there were a lot of edge cases we had to handle to make our app more resilient and prevent data loss.

### [25:21] Story 2 Takeaways and Helpful Tools

That brings me to the takeaways from Story 2. First, I didn't know that CRUD apps would have to be this complex! There are a lot of tutorials out there teaching you how to make a real-time collaborative to-do app using, say, [Socket.IO](https://socket.io/), and I've never seen any of them warn me about this. These are the problems we face when we try to build production-quality apps, and that's why I wanted to give this talk so much.

:::figure[[25:58] Libraries and databases that provide higher-level primitives for async coordination and sync.]{.framed}
![Slide: Tools can help! e.g. Rx, js-csp, redux-saga, Firebase, PouchDB, ...](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-db25-7ca7-8d9b-80bb734647c9-race-conditions-in-js-apps/frame-0045.webp)
:::

The next takeaway is that knowing your tools can help. There are higher-level primitives that can help you write code that's free of race conditions, such as [RxJS](https://rxjs.dev/), [js-csp](https://github.com/js-csp/js-csp), and [redux-saga](https://redux-saga.js.org/). There are also cloud providers and SDKs like [Firebase](https://firebase.google.com/), and open-source databases like [PouchDB](https://pouchdb.com/) that are designed to synchronize and work offline. If you can take advantage of them, that's great—you have fewer problems to solve.

### [26:49] Closing Thoughts: Awareness

Sometimes your circumstances might prevent you from using the tools you want. That's why, in my opinion, the most important thing here is to become aware of the existence of this class of problems. Even if you don't know the solutions or which tool to use, at least you know that you should try to avoid them.

:::figure[[27:46] Closing reminder: think carefully every time you write or see await.]{.framed}
![Closing slide: await](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/12/04/01a23fc5-e0d5-7971-9415-491d4fd4435f-race-conditions-in-js-apps/frame-0047.webp)
:::

To close this talk, I would consider this talk a success if you go home today and become more careful when you see the keyword `await` in your codebase. You don't have to be paranoid—just be aware that during an `await`, anything could happen. And maybe when you test your app, try double-clicking everything instead of single-clicking. The next time you see or write the word `await`, I hope you think about this talk.

Thank you!
