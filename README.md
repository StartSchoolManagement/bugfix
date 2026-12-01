# 🐛 Bug Hunt: The AI Said It Works

An AI built this app from one prompt and said: "Done! Everything is fully working."

It isn't. Today your team finds out what is broken, why, and fixes it.

## Get the app

1. Clone this repo, or use **Code → Download ZIP** and unzip it.
2. Open the folder in VS Code.
3. Open `index.html` in your browser.

No installs, no accounts. Everything is in one file: HTML, CSS and JavaScript.

## Your task

There are **more than 12 bugs**. Nobody is expected to find them all. Find and fix as many as you can.

Keep a bug log, one row per bug:

| # | What we saw | How we found it | Cause | Fix |
| --- | --- | --- | --- | --- |
| 1 | | | | |

## What the app is supposed to do

1. Show every idea as a card.
2. Add an idea with a title and the category chosen in the form. The input is empty again afterwards.
3. Blank ideas are not allowed. A message tells you so, and it disappears once you add a real idea.
4. Vote adds exactly one vote.
5. The filter shows only ideas from the chosen category.
6. "Top voted first" puts the highest votes at the top.
7. The counter shows how many ideas you see out of how many exist, for example "2 of 6 ideas".
8. Delete removes the idea you clicked.
9. Your ideas are still there after you refresh the page.

If the app does something else, you have found a bug.

## How to work

- One person shares their screen and types. **Swap the typist after every fixed bug.**
- Everyone else tests the app, reads the code and searches for answers.
- **AI rule for today:** you can ask AI to explain an error message or a concept. You can't paste the file and ask it to fix it. You will explain every fix yourselves at the end.

## Where to look

- Browser DevTools: **Console**, **Elements** and **Application**. Find out what each one shows you.
- Test like a user who wants to break it: empty input, refresh, new ideas vs old ideas, two features at the same time.

## Stuck?

Open only the hint you need.

<details>
<summary>Nothing shows up at all</summary>

Red text in the Console tells you the file and the line number.

</details>

<details>
<summary>We fixed the code, but the app is still dead after a refresh</summary>

Something saved earlier is still in your browser. Look in Application → Local Storage.

</details>

<details>
<summary>It works for some ideas but not for others</summary>

Compare an old idea and a new one. What is different about the data?

</details>

<details>
<summary>A feature works on its own but breaks when combined with another</summary>

Try it while a filter or sorting is turned on.

</details>

<details>
<summary>Fixing one bug showed us a new one</summary>

That is normal. Some bugs hide behind others.

</details>

## If time allows

- Add an idea called `<h1>hello</h1>`. What happens, and why is that a security problem? Fix it.
- Add one feature of your own: edit an idea, or limit everyone to one vote per idea.
- Push your fixed version to your own
