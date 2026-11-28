# React Quiz Arena: Answers

Name: John Kevin M. Repolidon
GitHub username: johnkevinrepolidon

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because React StrictMode runs effects twice in development, so the fetch for questions.json runs twice.
Actually: Two requests for questions.json appeared in the Network tab. This happens because StrictMode mounts, unmounts and re-mounts the component in development, so the effect ran twice. My prediction was correct.
P2: B, because question.json doesn't exist, so res.ok is false, the code throws an error, and the catch sets the status to error, showing "Could not load the questions."
Actually: The page showed "Could not load the questions." and the Console showed a 404 error for question.json. The fetch failed, res.ok was false, the code threw an error, and the catch set the status to error. My prediction was correct.
P3: C, because the reducer throws an error for the unknown action 'strat', so the page goes blank.
Actually: The page went blank and the Console showed "Unknown action: strat".
P4: A, because it's the wrong answer, so points stay 0 / 120, my pick turns red, the correct one turns green, and the others fade.
Actually: Points stayed 0 / 120, my option turned red, the correct one turned green, and the others faded.clicked. My prediction was correct.
P5: B, because the Next button isn't rendered yet when the click handler runs, so nextRef.current is null.
Actually: The Console showed an error about reading 'focus' of null.
P6: B, because when the game ends, Timer is removed and React runs the cleanup that clears the interval.
Actually: The interval stopped when the game ended, because React ran the cleanup.My prediction was correct.
P7: C, because I thought the timer would freeze.
Actually: The timer ran 2 seconds per real second. I was wrong: without the cleanup, StrictMode's extra interval kept running, so two intervals were ticking.was never cleared, so two intervals were both dispatching tick every second. My prediction was wrong, because I thought the timer would freeze, but the missing cleanup left an extra interval running.
P8: B, because each call to useLocalStorage creates its own separate state, so the other component won't update right away.
Actually: No, the other component did not show it right away. Each call has its own state.
P9: C, because each keystroke re-renders Leaderboard and StrictMode renders twice, so 3 keystrokes × 2 = 6.
Actually: "sorting" was logged 6 times. Without useMemo, the sort runs on every render.
P10: B, because Header uses useContext outside the provider, so the value is null and reading difficulty from it crashes the page.
Actually: The page went blank and the Console said it cannot read "difficulty" of null. Header was outside the provider, so useContext returned null.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1: The page was blank with a "Too many re-renders" error. onClick={giveBonus()} calls the function during render, which sets state and loops. Fixed with onClick={giveBonus}.
Bug 2: The name box lost focus after every letter. NameField was defined inside PlayerCard, so it was remounted on every render. Fixed by moving NameField outside PlayerCard and passing name and setName as props.
Bug 3: Bonus added only 1 XP. setXp(xp + 1) used the same old xp five times. Fixed with setXp((x) => x + 1).
Bug 4: The badge appeared late. badges.push changed the state array directly, so React saw no change. Fixed with setBadges([...badges, 'Badge ' + (badges.length + 1)]).
Bug 5: A lone 0 showed before the first badge. badges.length && ... renders 0 when empty. Fixed with badges.length > 0 &&.