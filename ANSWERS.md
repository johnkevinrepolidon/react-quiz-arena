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
P3: C, because the reducer's default case throws an error for an unknown action type ('strat'), so React crashes the component and the page goes blank with an error in the Console.
Actually: The page went blank after I clicked Start, and the Console showed the error "Unknown action: strat". The reducer's default case threw because it had no case for 'strat'. My prediction was correct.
P4: A, because "A string of HTML" is the wrong answer, so the points stay 0 / 120. The reducer stores my pick, my option turns red, the correct option turns green, and the other two fade.
Actually: The points stayed at 0 / 120. "A string of HTML" turned red, "JSX that describes the UI" turned green, and the other two options faded. The options could no longer be clicked. My prediction was correct.
P5: B, because when the click handler runs, the Next button has not been rendered yet, so nextRef.current is null and calling .focus() on it throws an error about null.
Actually: The Console showed "Cannot read properties of null (reading 'focus')". At click time the Next button isn't in the DOM yet, because it only renders after the answer state updates, so nextRef.current was null. My prediction was correct.
P6: B. The status becomes finished, App stops showing <Timer>, and React runs the effect's cleanup.
Actually: The interval stopped when the game ended. The status became finished, App stopped rendering <Timer>, and React ran the effect's cleanup, which called clearInterval. My prediction was correct.
P7: C. 0: the timer freezes
Actually: The timer did not freeze. It counted down 2 seconds for every real second. Without the cleanup, StrictMode ran the effect twice in development and the first interval was never cleared, so two intervals were both dispatching tick every second. My prediction was wrong, because I thought the timer would freeze, but the missing cleanup left an extra interval running.
P8: B, because each call to useLocalStorage creates its own separate state, so the other component won't update right away.
Actually: No, the other component did not show it right away. Each call has its own state.
P9:
P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5: