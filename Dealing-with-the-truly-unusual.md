# Dealing with the truly unusual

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