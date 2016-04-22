# CS 4225: Homework 6. March 2 at 9 AM#

## Objectives ##

• Learn to avoid deadlocks


• edu.westga.philosophers.application

– Contain the main method which prints “Begin” to the screen,
begins all threads, waits for 10 seconds, then sends a stop signal
to each of the threads, then prints “End” to the screen. (The
end message lets me know the program terminated successfully.)

• edu.westga.philosophers.model

– public Fork(): Sets an internal boolean named available to
true. Works like a boolean semaphore. (See chapter 5 on semaphores.)

∗ public boolean isAvailable(): returns this.available

∗ synchronized public void lift(): Acts like a “down” operation
in a semaphore. Calls this.wait while this.available is false.
Sets this.available to false. Must wait 50/1000th of a second.

∗ synchronized public void putDown(): Acts like a “up” operation in a semaphore. Sets this.available to true. Calls
this.notifyAll().

– public Philosopher(String name, Fork first, Fork second) implements
Runnable: Sets up a Philosopher with a name, the first
fork to grab, and the second fork to grab, as wells as a keepWorking
boolean which is set to true.

∗ public void run(): Does the following on an loop as long as
keepWorking is true. Each action should be accompanied by
a message saying that the action has been completed.

1. Picks up the first fork
1. Picks up the second fork
1. Eats for 0.5 seconds
1. Puts down the second fork
1. Puts down the first fork
1. Thinks for 0.5 seconds

∗ public void stop(): set keepWorking to false.

– public Butler: I’m being purposely vague on the description of
the Butler. The Butler only allows four philosophers to sit at
the table. It must have these two methods:

∗ arise(): Called when a philosopher gets up.

∗ sitDown(): Called when a philosopher sits down.

In order to solve this problem, you will have to modify Philosopher in order
to communicate with a single Butler each time it wishes to sit down and arise.
Here’s an example of an ideal run. Notice that the first five actions should be
the same no matter what happens in your run. If you named your philosophers
the same as mine, the first five lines after Begin should be the same as mine.
