# Fundamental Design Principles based on Cognition in Humans

This is an attempt to organize some thoughts about the nature of programming, from languages to libraries to tools, to help guide more specific design choices.  These ideas are based in part on an understanding of human cognition based on years of computational cognitive neuroscience research.

## Natural language as the model: power, compositionality, universality, and the cost of learning

Human natural language is the model we should seek to emulate with programming languages.  Our languages provide powerful conceptual units, represented by words, that allow us to communicate the relevant bits of information, and each word is sufficiently independent, and our syntax structures sufficiently flexible, so that we can effectively express novel ideas through novel combinations of such words.

The power of the word has long been appreciated: knowing or using someone's name has long been associated with issues of power, control, and respect, from the Bible to Harry Potter.

As a culture, words that capture important concepts become widely used, while obscure, irrelevant ones dwindle away (e.g., *phlogiston*).  Thus, over time, we cultivate words that *work*.

There is a very real cost to introducing new words: if you start using a new word, and nobody knows what it means, that doesn't work very well, and if you have to explain it over and over again, it pretty much loses its value.  Thus, the cost of everyone having to learn the shared language introduces a strong pressure for having a more compact, efficient lexicon, rather than a more extensive set of more low-frequency words.  It also favors strong standards (e.g., standard libraries, naming conventions, etc) and discourages reinventing the same old wheel with a new name..

Ultimately, there is a form of *Occam's razor* operating: language should be as simple as possible, but still rich enough to express everything we really need and want to say.  The more frequent and important things get their own dedicated words, but other less frequent things should be expressed through combinations of other words.

There are, however, major individual differences in language preferences.  Some people strongly prefer more florid, obscure word choices, while others are more minimalist and laconic.  Sometimes obscure words become fashionable due to their sheer novelty or other forms of cultural cachet (e.g., "bespoke").  Thus, there may not be a single optimal design choice that will satisfy everyone, but nevertheless hopefully everyone can appreciate the value of a "plain spoken" language for effective, clear, accessible communication.

## Control

Programmers, like people more generally, crave control.  Indeed programmers are likely to be extreme control freaks, and seek comfort in an unpredictable and often nonsensical world, by creating their own domains of complete control and order.

Control can be manifest in many different ways:

* Organizing and categorizing things, in various different forms, e.g., by creating elaborate type hierarchies that impose a clear taxonomy of structure on a problem.

* Controlling and limiting what others can and cannot do, e.g., by hiding various things and ensuring that they are not modified or used incorrectly, etc.

* Optimizing various things to perform the best way possible (according to various metrics), even if it requires a lot of extra effort.

* Implementing something your own special way, even if another implementation already exists.

## Power

Programmers also love to be able to write compact expressions that achieve significant functionality.  This goes back to the power of the word: if you can slay an entire problem just by pronouncing a single magic incantation, how cool is that!  Regular expressions (regexp's) are a classic example of this, as are the annual contests for writing the most powerful [one-liners](https://en.wikipedia.org/wiki/One-liner_program).

Often, however, this form of power comes at the cost of comprehension: the resulting code is obscure to all but the most "elite", and indeed often the objective is to demonstrate one's eliteness.

Again, a programming language is fundamentally like a natural language, in that one of its most important functions is to communicate clearly what it is doing.  Thus, power is a double-edged sword that must be balanced against its impacts on communication, just like the introduction of obscure words.

## Concreteness vs. Abstraction

The human brain strongly favors reasoning about concrete, familiar situations, compared to abstract ones.  The famous [Wason card selection task](https://en.wikipedia.org/wiki/Wason_selection_task) demonstrates this amply, as does the pervasive inability of people to transfer knowledge learned in one specific task to another.

In programming, this means that having things be concrete, clear, and explicit makes them easier to understand compared to more abstract, generic systems.

If math equations were written with good explicit variable names, they would be much easier for most people to understand:

```
force = mass * acceleration   vs.   f = ma
```

This factor likely explains why functional programming languages, like lisp and more modern variants (Haskell, Erlang, etc), which are extremely elegant and powerful, are nevertheless not as popular as more explicit procedural languages.  Using the same syntax and constructs for everything is actually more confusing than not, until you get used to thinking that way.  It is like making sentences out of vague words like *this*, *that*, etc, instead of using more explicit, concrete words.

C and Go etc have distinct keywords and syntactic structures that visibly distinguish different types of control vs. expression statements, and this concreteness and differentiation gives the mind something to latch onto, whereas "everything is an expression" or a list, while more powerful and elegant, is also just too slippery to grasp.

Likewise, multiple levels of indirection (pointers, references, etc) are confusing because they introduce abstractions on top of the concrete raw data elements.  And yet they are extremely powerful.

## Freedom vs. The Tyranny of Choice

Freedom is cherished, as a correlate of control: we really want to be in control of our own destiny etc (even if that may be somewhat illusory).  On the other hand, [having too many choices is aversive](https://en.wikipedia.org/wiki/The_Paradox_of_Choice) -- uncertainty is one of the most unpleasant mental states, and excessive choice creates uncertainty.  Thus, a programmer faced with many different ways to achieve the same result can experience aversive uncertainty, even as these different choices allow others to experience a sense of freedom to implement something in exactly the way they want.

The endless debates about how best to format code represent a clear example of this tradeoff -- everyone has different, often strongly-felt preferences, and yet having a single strong standard makes code more consistent, readable, and eliminates uncertainty and needless degrees of freedom, so that people can focus on the actual problems being solved.

## Summary

Any given language, program, tool, etc must satisfy the above basic human cognitive needs, to at least some extent.  But it is clear that control, power, and freedom are dimensions where excess can be negative, and many languages may indulge those excesses, to the delight of some but ultimately to the detriment of the language overall.

Because of strong individual differences, it is unlikely that a single optimal design exists, but at least we can be aware of the relevant tradeoffs, and it is possible to identify consistent design choices that optimize certain ends of the spectrum.  And some of the factors, such as the power of flexible recombination and coverage of key high-frequency needs, are clearly essential.

## Key programming principles

We can distill the above down to a few core principles:

* The programming language should have powerful "words" (primitive functional elements) that allow people to solve the problems that are most frequently encountered and are the most important.

* These primitive elements should be able to be easily and flexibly recombined to solve novel problems.  To the greatest extent possible, each element should sensibly interoperate with the other elements.

* Having dedicated primitive functional elements for low-frequency cases, which can be easily solved using combinations of other elements, creates a significant learning burden, and uncertainty in terms of many different ways to achieve the same outcome, and should be avoided. 

* Supporting and encouraging powerful yet obscure code should also be avoided.  Code should be powerful and *transparent*.  This is typically achieved by the flexible and sensible recombination of elements in well-understood ways.

# Applications to Specific Cases

We can apply the above principles to specific cases, to see how they operate in practice.  Again, there are strong individual differences and not everyone will agree, but at least everyone can hopefully agree that various consistent choices can be consistently applied.

## Go vs. C++

As well-expressed in [Rob Pike's Blog](https://commandcenter.blogspot.com/2012/06/less-is-exponentially-more.html), the explicit goal in designing Go was to simplify and thus improve C++, and many of the above points are addressed in that blog (without the explicit reference to established cognitive principles).

C++ can be critiqued along several dimensions:

* It supports many different ways of solving the same problem, and provides perhaps excessive levels of control over minute details of the implementation, at the significant cost of overall language complexity.  The existence of things like `const` and `private` vs. `protected` etc. all provide levels of control that can satisfy one's obsessions, but ultimately create a lot of complexity without significant direct functional benefits.

* The class-based type system encourages deep taxonomical hierarchies of classes, which satisfies the desire to organize and systematize, but works directly against the goal of flexible recombination.

* Templates provide significant power, but lead to obscure, hard-to-understand code.

* Many new language features have been introduced, often without consideration for the burden of learning and sheer language complexity that these cost.  Indeed, the original designer of C++ has strongly critiqued this [aspect of the language](http://www.stroustrup.com/P0977-remember-the-vasa.pdf) -- see also [wikipedia](https://en.wikipedia.org/wiki/Criticism_of_C%2B%2B).

* Perhaps paradoxically, C++ is also not powerful enough, in that it does not provide primitive-level support for important data types that are used at very high frequency, particularly dynamic arrays / lists and hash-table based maps or dictionaries.  Thus, it delegates this functionality to various libraries, and only relatively recently has the standard library provided solid standardized support for such types.  As a result, widely-used toolkits such as Qt and boost are not well integrated with the more recent standard library types.  Furthermore, the standard library is not known for its consistency and clarity in naming, making it more difficult to learn.

* There is a strong vertical dependency of these C++ libraries, where you have to buy into specific data types in order to leverage much of the functionality, significantly limiting the ability to mix-and-match and recombine to solve novel problems.  These data types make very different decisions about basic memory management strategies etc.  If the C++ language had started out with a strong standard library, this tower of babble may not exist, but on the other hand, people have strong feelings about which choices are best, so maybe they still would.

By contrast, Go was designed to provide a much simpler overall language that nevertheless provides high-power primitive types including slices and maps, which seem to satisfy the vast majority of data structure needs.  All the basic types interoperate sensibly and flexibly, creating an ideal level of combinatorial power.  Furthermore, because the basic language provides most of what you need, the standard library is all about supporting more specific domains of functionality, without the vertical dependencies on specific data type choices (those choices are built into the language itself).  It is much easier to understand these separate, small, focused, independent packages (libaries) compared to the more deeply nested, hierarchical structure of standard C++ libraries.  Thus, by restricting choice and freedom, but providing essential powerful elements, Go achieves greater overall flexibility and power, *and* is easier to understand. 

Furthermore, the builtin `package` way of structuring code, with the package name becoming an obligatory part of the way you access its functionality, strongly encourages small, independent structuring so you can end up with nice, short, sensible two-part qualified names.  In effect, a package functions much like a class in C++ -- a way of encapsulating a set of related functionality.  But instead of cramming sub-types, sub-classes, and static methods all into a monolithic C++ class, which then becomes more of a giant hairball (which you inevitably then inherit en-mass to customize and override), the Go package is naturally heterogenous, and its functionality can be accessed in a very independent, combinatorial, mix-n-match manner.  The deliberately "mixin" nature of the `interface` mechanism compared to C++ class inheritance, and the builtin reflection that applies automatically to everything, also clearly facilitate the compositional power of Go.

In summary, relative to C++, Go raises-up the base level of functionality in the language so that extra stuff is not routinely required to get most work done, has features that explicitly support compositional combinatorial solutions, and then provides clean, well-designed, highly compartmentalized libraries whose functionality can be easily and arbitrarily intermixed to solve novel problems.  Furthermore, there are many language features designed explicitly to *prevent* the kinds of powerful one-liners that are more powerful than sensible.  It really takes comprehension seriously as a primary goal of the language ("code is read much more often than it is written").

Python also shares many of the same advantages as Go, in providing core language support for many powerful data types and other functionality, and having an extensive, well-designed standard library.  However, from a pragmatic perspective, its lack of strong typing makes it prone to many hard-to-discover bugs, and its dynamic, interpreted nature limits the runtime speed considerably, relative to a compiled language such as Go.

## One-off vs. general-purpose, systematic solutions

Within any language, there is the potential to write more systematic, all-encompassing general-purpose solutions, vs. more opportunistic, one-off, "bespoke" code that solves a single specific problem.  The control force (on the part of the general solution designer) pushes in favor of the more systematic solution, as does the prospect of optimizing the degree of code sharing across various more specific use-cases.  Furthermore, features / bug fixes added to the general system can potentially "float all boats".

But the counterveiling forces include the cost for users to understand and use the more comprehensive system, and the limitations it inevitably imposes when an unanticipated need arises.  Furthermore, changes in the general system often require updates in specific domain code (which is often maintained by someone less familiar with the guts of the general system).  Thus, the end-user / specific problem ends up suffering a significant loss of control by tying their fate to the general solution.

In many ways, programming languages and standard libraries are general, all-encompassing solutions, and thus the principles explored above apply here as well.  That is, *if* you can structure a general solution in terms of a small number of combinatorial elements that can easily be composed to solve a wide range of problems, in a way that is concrete and relatively easily understood, then that is likely to be desirable.  However, if your general solution involves a large number of interdependent, low-frequency options that must be processed and understood to achieve desired functionality, then it introduces significant learning time demands on the user, and is less likely to generalize to novel problems.

## Emergent was pretty bad..

Our [emergent](https://grey.colorado.edu/emergent/index.php/Main_Page) neural network simulation system does not fare well according to the above criteria.  It employed classic deeply vertical C++ class hierarchies, that supported custom, non-standard data types for Lists and Matricies etc.  Much functionality was randomly packed into the monolithic `taMisc` class static methods, and the `taBase` class has no less than 273 virtual methods supporting a huge range of functionality.  Much of this functionality supports the 'ta' type-access reflection system, but that creates a strong distinction between taBase and all other class types, which do not directly support reflection, establishing significant barriers to compositionality, etc.  Furthermore, lots of dependencies on a specific project structure and many other complex data structures etc were baked into the system, making it very hard for new programmers to understand, and to adapt to novel problem domains, etc.

