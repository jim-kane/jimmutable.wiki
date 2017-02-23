# Don't make me think

One of the core principles of jimmutable is that a method's signature should tell you everything you need to know to safely use it.  Read on to see how this works.

# Method signature conventions

In jimmutable, if you see a method signature like this:

`String prettyPrintXML(String unformatted_xml)`

Then it means: do you worst.  No matter what you give me as an argument: `null`, JavaScript, the complete text of war an peace, whatever, I will work and give you the right answer.  I hope it is immediately obvious to you, dear reader, that the `prettyPrintXML` function does not have a snowballs chance in hell of being this rugged.  As a result, it has a method signature of 

`String prettyPrintXML(String xml, String default_value)`

(You can see it yourself, it is a real function in `JavaCodeUtils`)

What does a signature like this mean?  It means, give me *anything* you want for `xml`.  I will *try* to pretty print it.  If I can't make this happen (hey, I can't pretty print the text of war a peace) I will return `default_value`.  I won't throw an exception (checked or unchecked).  I won't print a bunch of a garbage to System.out.  I will, simply, return `default_value`

# Conventions for getters

Imagine that you have a jimmutable class, `Book`.  This is shockingly easy to imagine as there is, in fact, a `Book` class implemented in `org.kane.base.examples`, but I digress.  A `Book` has  several fields, one of which is title.  As we might expect, `Book` implements a method to get the title.  Its signature is as follows:

`String getSimpleTitle()`

Whenever you see a `getSimpleXXX` in jimmutable, you know a couple of things:

1. A non-null value will always be returned
2. Nothing too bad can happen (no exceptions, infinte loops, many seconds of computation, etc.)

Now, some books have an ISBN (International Standard Book Number) (Yes, virginia, there are books in the world that _do not_ have a ISBN).  The method to get ISBN, therefore, looks like this:

`String getOptionalISBN(String default_value)`

You probably have already stopped thinking, and this is a good thing!  You know, intuitively, what this means.  For the record, I will share with you that, whenever you see `getOptionalXXX` in jimmutable:

1.)  The field you are getting may be set, or it might be unset
2.)  If the field is set, then the function will, trivially, return the value to you
3.)  If the field is not set, then the function will return `default_value` to you
4.)  The function won't take any significant amount of resources to execute, and won't do anything too bad (throw an exception etc.)

# Complicated functions

Ok, so, what if I want to write a function that is truely complicated.  Something like, for a book, examine the text and tell me if the book is in iambic pentameter (note: for the  record, I have no idea how to implement this function).  In that case, the function signature will have the word `Complex` in it.  For example:

`Boolean getComplexIsIambicPentameter(Boolean default_value)`

or

`Boolean computeComplexIsIambicPentameterByExaminingProse(Boolean default_value)`

What do we know when we see Complex?

1.)  This function requires some thought
2.)  It might take a while to run
3.)  It might not work -- when it does not work, it will return `default_value`