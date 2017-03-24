# Do I really have to? 

For the love of all that is sacred YES. The more comments the better. In proprietary code, your own personal code, you can get away with not doing it because everyone who is ever going to work on it will already be familiar with the code but with an open source project (especially with newbie programmers) we don't have that luxury. We don't even have the luxury of always having the original developers on hand to explain the code. 

Therefore it is extremely important to comment and document as you go but there is such a thing as bad commenting. Comments that do not actually explain the why and the how for example, but do explain the what and the when (which is often already apparent) are examples of bad comments. 

Most comments can be avoided by adhering to naming variables properly and making sure the code is properly factored. If there is a need for a lot of comments, it is likely that the code needs to be refactored to be more readable. 

# Doxygen
[_The Manual_](http://www.stack.nl/~dimitri/doxygen/manual/)

While code does need to be commented, we are hoping to use Doxygen in order to provide a suitable documentation source so that it can be used by any developer wishing to get their hands dirty. This makes it easier for developers but only as long as they leave a trail of good comments behind. 

# Syntax

Vega Strike makes use of three commenting syntax. 

* C-style: `/* */` Often referred to as multi-line comments.
* C++-style: `// ` Often referred to a single-line comments.
* Doxygen-style: `/** **/`

# Standards

Any comment should not describe what the code is doing or how it is doing it, that should be mostly be apparent. Instead the comment should focus on what the code is for and why it's done that way. It is preferable to follow Doxygen manuals here. 

# Basic Layout Example
```
/**
 * Licence: GNU v.3 (link)
 * Description: What is happening in this file and if necessary, what isn't happening.
**/

/** Function Description **/
double buying(int vegetable, int count)
{
  /**
    \param vegetable The vegetable that the customer picked up.
    \param count The number of said vegetables that were picked up.
    \return The total cost of the vegetables. 
  **/
   
   /** Local variable defining the cost of a carrot. **/
   double carrotCost = 9.99;

   ....

   return cost;
}
```

# Extra Resources
[Improving Software](https://improvingsoftware.com/2011/06/27/5-best-practices-for-commenting-your-code/)