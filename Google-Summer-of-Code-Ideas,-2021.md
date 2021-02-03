Here are some ideas for student projects during GSoC 2021. Ideas should be estimated to take about 175 hours of work to finish.

## For Theoreticians

Projects under this heading would be especially fun for students who have some interest in abstract theory, either in logic or in theoretical computer science

### A.1. Design and create an environment for larger-scale proof development in Carnap

### A.2. Add support for the Lambda Calculus in Carnap

(Equational theory, "programming" exercises asking for lambda expressions with certain reduction properties)

### A.3. Implement one or more systems for deriving typing judgements

(for example the calculus of constructions)

### A.4. Create an interface and some languages for learning about programming language semantics in Carnap

### A.5. Create a "proof-linter" than warns about common pitfalls in proofs, and offers suggestions for avoiding them

Picking up on research described here: http://www.cs.cmu.edu/~cogito/cptproject.html#pubs

### A.6. Implement one or more interesting theorem provers

## For Engineers

Projects under this heading would be especially fun for students who want to think about the nitty-gritty details of implementing an awesome web application using Yesod and GHCJS

### B.1. Create a unit testing suite for Carnap

### B.2. Create a pandoc-markdown-editor Yesod subsite

Analogous to http://markup.rocks/

## For Designers

Projects under this heading would be especially fun for students who have an interest in frontend web technologies, like JavaScript and CSS, and who want to create compelling interactive visual representations of beautiful ideas.

### C.1. Webcomponents for Semantics

(Tarski's world, Kripke Frames, etc)

### C.2. Migrate Carnap's existing exercise widgets to webcomponents

## For Learners

Projects under this heading are low-overhead and high-impact. They won't require a lot of preexisting expertise, but getting them done will be really helpful to the project. Projects under this heading are ideal for people who are new to programming in Haskell or new to programming in general, and who want to do something that makes a difference while they learn.

### D.1. Internationalization

Carnap is currently English only, in spite of having users in non-English-speaking parts of the world. One big enhancement that would be relatively straightforward to make would be if both the Carnap server and the carnap client-side application were to detect the users language preferences and defer to those whenever possible.

*Expected Outcomes*: A mechanism for detecting the user's language preferences on client and server. Support for one or more non-English languages, with a design that makes adding additional languages only as hard as providing translations for the relevant messages.

*Skills required/preferred*: beginner JavaScript, beginner Haskell, web standards.

*Possible Mentors*: Graham Leach-Krouse ([@gleachkr](http://github.com/gleachkr))

*Difficulty*: Easy

### D.2. A command-line tool for Carnap