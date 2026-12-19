# Answers

## What did you predict for Warmup.js, and what did it print? Explain the first line and the error from Part B

### I predicted that for the value of a the console would print undefined beacuse the it has been declared using a var and the variables declared using a var are hoisted. Js assigns a default value of undefined to variables declared with var. at the same time for b i predicted that it would throw a refrence error. 

### For the console.log(original[0], copy[0]); I predicted it to print 99 1 which it did because in copy we made a copy of the original array and then modified it. where as in alias we just refrered to the same place in memory as the original. 

### For the make counter problem , its a concept of closure where we would keep the variable declared in the outer scope in memory even after its executions is completed.

## Why did Loop finished print before Async read finished? Who did the reading while your loop was running

### because JS hands over the async task to the microtask queue and handles the synchronous tasks first. In this case file reading was an async task and it got scheduled in the microtask queue and it moved on to the next synchronous task, and once the call stack was empty it printed the value from the async task

## How does tracker remember spent after createBudgetTracker has returned?

### because it forms a closure with the outer function and remebers the value of any variable declared in its parents scope

## What does the ^ in front of the lodash version in package.json mean, and why is package-lock.json created

### ^ symblo allows minor and patch updates within major version mentioned in the version number. eg : ^4.61 would allow path and minor updates lower than major version 5. Package lock is created to record thh exact versions that the project resolves.