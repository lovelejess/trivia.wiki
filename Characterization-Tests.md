> “I need to make a change, but I don’t know what tests to write”

* Tests that document the actual current behavior of the system
* Used to preserve behavior

## How To Implement: 

1. Use a piece of code in a test harness
2. Write an assertion that you know will fail
3. Let the failure tell you what the behavior is
4. Change the test so that it expects the behavior that the code produces
5. Repeat.

## Try It Out!
* Write a characterization test using the method above to describe what the `wasCorrectlyAnswered` and `roll` method does

**Next Up:** [Sprout Method](https://github.com/lovelejess/trivia/wiki/Sprout-Method)