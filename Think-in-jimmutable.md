# Don't Make Me Think

"Don't make me think" is one of the core tenants of jimmutable.  The theory goes something like this: each day we wake up and greet the world.  At this moment of waking, we posses only a finite amount of mental energy.  Think of it like a book of matches.  The solution of each and every mental problem we confront during the day burns one of these matches.  When our matchbook is empty, we are done.  Time to go fishing, play golf, go for a walk, anything but more mental effort.  Trying to work more after our matchbook is gone is just like trying to start a fire with no matches -- you can do it, but its *way* easier with matches.

If you accept this state of affairs as being consistent with the human condition (as this author does) than one thing you can do to make your life as a programmer better is to write your code in a way that does not constantly present you with mental puzzles.  

How does this happen?  I think a simple example will help shed light on things.  Imagine, if you will, a function whose purpose is to pretty print (neatly indent etc.) XML.  Outside of jimmutable, one common method signature for such a function might be:

`String prettyPrintXML(String unformatted_xml)`

 What is so hard about that?  Well, let me ask you something, based on that method signature, what does `prettyPrintXML` do if the input is `null`?  What does it do if `unformatted_xml` is not a valid XML document?  Does it throw an unchecked exception?  If so, which one(s)?  Does it simply return its input?  It is, actually, a touch of a puzzle.  

Now, sure, you can go and read the JavaDoc for the function.  Maybe the author will have been good enough to clearly document the error conditions.  Maybe not, so... ctrl click in eclipse and onto the source code... DOH!  I don't have the source jar installed.  Ok... ummm... well, lets write a short little program to test it... BLAM!  One match burned.

# A better way

jimmutable is designed to be used "in the heat of battle".  You know, you have your tunes blaring in your headphones and you are cranking out code.  You are getting things done!  You don't have time to check no stinking error conditions, you have sh!t to do!  jimmutable is great for this because code written in this style is written with a commitment never to make you think.  This is achieved by **always** following a pattern.  One of jimmutable's patterns is that the error behavior of a method will always be trivially understandable from its method signature (which you can't help but see from autocomplete in eclipse while you are pounding klocs (thousands of lines of code) out.

# How to think in jimmutable

1.  [Method signatures that tell you (most) everything you need to know about how a function works](/jim-kane/jimmutable/wiki/Method-signatures-in-jimmutable)
2.  Throw unchecked exceptions when the truly unusual happens
3.  Immutable objects make life easy and code safe



# Dealing with the truely unusual

Imagine, dear reader, that you are coding a new class `BookUtils` and it implements a function that checks to see if the title of a book is a palindrome (the same spelled forward or backward) (For example, Seveneves by Neal Stephenson, ISBN 0062334514)


As you start to code this function, all seems well... 

```java
static public boolean isTitlePalindrome(Book book)
{

     return new StringBuilder(book.getSimpleTitle()).reverse().toString().equals(book.getSimpleTitle());

}
```

Ahh, but now you have a problem.  What if, just what if, some jerk decides to pass in a `null` book.  This is, to put it mildly, super crazy unlikely.  Its probably only going to happen in development etc. and its going to make our code dumb to always have to have a default value etc. for such an edge case.  Don't worry -- in this case, jimmutable uses unchecked exceptions to "get those jerks right back".  Here is how you code this:

```java
static public boolean isTitlePalindrome(Book book)
{
     Validator.notNull(book);
     return new StringBuilder(book.getSimpleTitle()).reverse().toString().equals(book.getSimpleTitle());

}
```





