# Don't Make Me Think

"Don't make me think" is one of the core tenants of jimmutable.  The theory goes something like this: each day we wake up and greet the world.  At this moment of waking, we posses only a finite amount of mental energy.  Think of it like a book of matches.  The solution of each and every mental problem we confront during the day burns one of these matches.  When our matchbook is empty, we are done.  Time to go fishing, play golf, go for a walk, anything but more mental effort.  Trying to work more after our matchbook is gone is just like trying to start a fire with no matches -- you can do it, but its *way* easier with matches.

If you accept this state of affairs as being consistent with the human condition (as this author does) than one thing you can do to make your life as a programmer better is to write your code in a way that does not constantly present you with mental puzzles.  

How does this happen?  I think a simple example will help shed light on things.  Imagine, if you will, a function whose purpose is to pretty print (neatly indent etc.) XML.  Outside of jimmutable, one common method signature for such a function might be:

`String prettyPrintXML(String unformatted_xml)`







