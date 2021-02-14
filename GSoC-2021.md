Here are some ideas for student projects during GSoC 2021. Ideas should be estimated to take about 175 hours of work to finish.

## For Theoreticians

Projects under this heading would be especially fun for students who have some interest in abstract theory, either in logic or in theoretical computer science

### A.1. Design and create an environment for larger-scale proof development

Carnap supports formal set theory and arithmetic. These languages could be used for larger-scale proof development, for example in an "introduction to proof" class for mathematics students that could follow an introductory logic course taught using Carnap. However, Carnap's current focus is on smaller proofs, and so Carnap doesn't yet support lemmas, programmable tactics, or any of the niceties that would make it practical to give formal proofs of interesting mathematical facts. If text-based, this could dovetail nicely with project D.2 below. The results of project A.6 would could also contribute to this project.

*Expected Outcomes*: An ergonomic environment (text-based or graphical) for developing large-scale proofs in the browser using Carnap. 

*Skills required/preferred*: Intermediate Haskell, Formal Logic

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr)), Jake Ehrlich ([@JakeEhrlich](https://github.com/JakeEhrlich))

*Difficulty*: Medium

### A.2. Add support for the lambda calculus

The Lambda Calculus is an important formal language (for logic and CS) that Carnap does not yet support. This project would aim to 1. add the untyped lambda calculus to Carnap's list of supported languages 2. develop some interesting exercises in which students can interact with the lambda calculus. Ideas for (2) include implementing one or more equational theories in the untyped lambda calculus, and developing an "λ-programming" environment where students can enter lambda terms and either observe their behavior under different reduction strategies, or be challenged to produce a given behavior. This would enrich Carnap's support for the [Open Logic Project](https://openlogicproject.org/).

*Expected Outcomes*: Adding an untyped lambda calculus to Carnap's supported languages. Create one or more interesting exercises types for introducing students to the lambda calculus.

*Skills required/preferred*: Intermediate Haskell, some exposure to the Lambda Calculus

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr)), Jake Ehrlich ([@JakeEhrlich](https://github.com/JakeEhrlich))

*Difficulty*: Medium

### A.3. Implement one or more systems for deriving typing judgements

Carnap does not yet have support for any formal systems that can be used to derive typing judgements, of the form "this term has this type in this context". But formal systems of this kind are important in computer science and the foundations of mathematics, and are used in many contemporary proof assistants (e.g. Coq). Adding support for a system that can be used to derive typing judgements would make Carnap useful as a tool for introducing students to this aspect of type theory.

*Expected Outcomes*: One or more languages for typing judgements. One or more deductive systems for deriving typing judgements.

*Skills required/preferred*: Intermediate Haskell, some exposure to type theory.

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr)), Jake Ehrlich ([@JakeEhrlich](https://github.com/JakeEhrlich))

*Difficulty*: Medium

### A.4. Create an interface and some languages for learning about programming language semantics in Carnap

Carnap's semantics allow compound sentences to take semantic values that are data structures (e.g. `Bool`). But semantic values can also be inhabitants of other Haskell types, including monadic types whose inhabitants are computations. So, it should be possible to use Carnap as a toolkit for creating languages with compositional semantics, whose semantic values are, for example, stateful computations in a `State` monad, or even computations with side-effects in the `IO` monad, somewhat in the spirit of denotational semantics.

*Expected Outcomes*: A set of lexical components for building programming language prototypes compositionally. Interactive exercises for using some languages built in this way. A literate Haskell program that serves as a tutorial for building programming languages in this way.

*Skills required/preferred*: Intermediate Haskell, Programming Language Theory.

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr)), Jake Ehrlich ([@JakeEhrlich](https://github.com/JakeEhrlich))

*Difficulty*: Hard

### A.5. Create a "proof-linter" than warns about common pitfalls in proofs, and offers suggestions for avoiding them

Even after they've learned the rules for generating proofs, students often have difficulty "finding the next step", or with spotting superficial errors in their own proofs. Carnap could use a facility that offers suggestions for how to proceed, and that warns about common pitfalls in proof development. Some academic work in this direction is [already](http://www.cs.cmu.edu/~cogito/cptproject.html#pubs) [available](https://scholar.google.com/scholar?cites=17723769861413793376&as_sdt=2005&sciodt=0,5&hl=en), so this project would involve engaging with research literature.

*Expected Outcomes*: A proof linter that consumes proofs and issues warnings and hints that would be helpful to students who are getting started with formal deduction.

*Skills required/preferred*: Intermediate Haskell, Formal Logic

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr))

*Difficulty*: Hard

### A.6. Implement one or more interesting theorem provers

Carnap's first-order equivalence and implication checking right now is fairly ad-hoc. Although it's adequate for allowing variant student translations, it is probably not adequate for use in a proof assistant. It would be a valuable contribution to implement one or more "professional grade" theorem-proving algorithms for use with Carnap's languages.

*Expected outcomes*: One or more interesting theorem proving algorithms, implemented:

1. In pure Haskell (for GHCJS compilation)
2. Abstractly in terms of typeclasses with instances for some of Carnap's first-order languages.

*Skills required/preferred*: Intermediate Haskell, Automated Theorem Proving

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr)), Jake Ehrlich ([@JakeEhrlich](https://github.com/JakeEhrlich))

*Difficulty*: Hard

## For Engineers

Projects under this heading would be especially fun for students who want to think about the nitty-gritty details of implementing an awesome web application using Yesod and GHCJS

### B.1. Create a unit testing suite for Carnap

Carnap is updated very regularly, and as a result suffers occasional breakage. This could be ameliorated with a unit testing suite, ideally one that both tests the core functionality of the libraries with an eye towards performance regressions, and also the various functions of the user interface (via something like [Selenium](https://www.selenium.dev/)). These tests should be maintainable and extensible. This project would dovetail well with project D.2 below.

*Expected outcomes*: A maintainable and extensible unit testing suite that guards against performance regressions and breakage.

*Skills required/preferred*: Variable, but probably some experience with automation, web development and scripting, possibly intermediate Haskell.

*Possible Mentors*: Graham Leach-Krouse, Jade Fink ([@lf-](https://github.com/lf-))

*Difficulty*: Easy

### B.2. Improve Carnap's build system and deployment model

There are a number of areas in which Carnap's Nix-based build system could be improved. 

1. Memory usage is excessive, often overloading Github's CI
2. The JS produced by GHCJS is excessively large, and could be [minified or even incrementally linked](https://github.com/ghcjs/ghcjs/wiki/Deployment
).
3. We rely on an outdated GHCJS-Dom, which is no longer present in Nix and creates headaches.
4. It would be very nice to have a maximally streamlined deployment flow, in order to encourage folks to set up new Carnap servers. A good place to start might be with the [UBC NixOps](https://github.com/ubc-carnap-team/carnap-nixops) configuration.

*Expected Outcomes*: Improved memory usage during building, and reduced size of the GHCJS output. Ideally a compelling and user-friendly deployment model for individuals building their own Carnap servers.

*Skills required/preferred*: Intermediate Haskell, Haskell Tooling (GHCJS, Cabal), Nix.

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr)), Jade Fink ([@lf-](https://github.com/lf-))

*Difficulty*: Medium

## For Designers

Projects under this heading would be especially fun for students who have an interest in front-end web technologies, like JavaScript and CSS, and who want to create compelling interactive visual representations of beautiful ideas.

### C.1. Webcomponents for Semantics

Carnap's user interface for constructing first-order models is fairly spartan (text input, no visual feedback). Other pieces of logic teaching software (notably [Tarski's World](https://en.wikipedia.org/wiki/Tarski%27s_World
), but see also [The Modal Logic Playground](http://rkirsling.github.io/modallogic/
)) have successfully incorporated rich visualization into similar kinds of problems. Carnap could serve as the back-end to rich logic visualizations on the web, handling the parsing of formal languages and the evaluation of formulas in models (or other structures) that the visualizations allow users to construct. If these visualizations were encapsulated as [webcomponents](https://developer.mozilla.org/en-US/docs/Web/Web_Components
), they might also be usable for other purposes or in future software.

*Expected Outcomes*: One or more webcomponents providing rich interactive visualizations of semantics for some of Carnap's languages (especially: first and second-order logic, modal logic, the language of set theory), and emitting data in a format that Carnap can the convert into a first-order model or other structure.

*Skills required/preferred*: Intermediate JavaScript, a first class in formal logic, possibly WebGL or other web graphics skills.

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr))

*Difficulty*: Easy

### C.2. Create a pandoc-markdown-editor Yesod subsite

New instructors using Carnap for the first time often find it challenging to get used to the markdown-based approach that Carnap uses for creating assignments. It would be a lot easier to make that leap if Carnap's web interface had a built-in pandoc markdown editor with live previews, similar to the editor available at [markup.rocks](http://markup.rocks/). And, it would be great if that editor was reusable---something that could be accomplished by leveraging [Yesod's subsite mechanism](https://www.yesodweb.com/book/creating-a-subsite).

*Expected outcomes*: A Haskell package, available on Hackage, implementing a pandoc markdown editor subsite capable of generating live previews of Carnap assignments.

*Skills required/preferred*: Intermediate Haskell, Web development (HTML, CSS, JavaScript), UX

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr))

*Difficulty*: Medium

## For Learners

Projects under this heading are low-overhead and high-impact. They won't require a lot of preexisting expertise, but getting them done will be really helpful to the project. Projects under this heading are ideal for people who are new to programming in Haskell or new to programming in general, and who want to do something that makes a difference while they learn.

### D.1. Internationalization

Carnap is currently English only, in spite of having users in non-English-speaking parts of the world. One big enhancement that would be relatively straightforward to make would be if both the Carnap server and the Carnap client-side application were to detect the users language preferences and defer to those whenever possible.

*Expected Outcomes*: A mechanism for detecting the user's language preferences on client and server. Support for one or more non-English languages, with a design that makes adding additional languages only as hard as providing translations for the relevant messages.

*Skills required/preferred*: beginner JavaScript, beginner Haskell, web standards.

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr))

*Difficulty*: Easy

### D.2. A command-line tool for Carnap

Carnap's proofcheckers and other tools are used in the browser, but most of the underlying functionality exposed there is actually part of the main Carnap library, and could also be compiled to run natively. This project would involve the creation of tool for checking proofs (and perhaps exposing other functionality available in the browser) using Carnap on the command line. This should incorporate both a "batch mode" (useful for unit tests) and an "interactive mode".

*Expected Outcomes*: A command line tool for checking proofs with Carnap, with both a batch mode and an interactive mode. Bonus points if the interactive mode makes use of the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/).

*Skills required/preferred*: Intermediate Haskell, (perhaps interest in LSP)

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr)), Jake Ehrlich ([@JakeEhrlich](https://github.com/JakeEhrlich))

*Difficulty*: Easy