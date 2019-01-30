This might seem like a very simple game. However, anyone that has programmed in Haskell can confirm it is a very hard language to work with. Haskell is a functional programming language, which requires entirely different thinking than the usual imperative programming languages. Everything in this language works recursively, which means every argument which keeps the game running has to be passed along. The syntax is very compact and abstract and the code is hard to break down into smaller easy pieces. Debugging can be a pain, since especially for beginners, the stated errors can be very abstract.
Built in Haskell with the Gloss library
The asteroids are parsed from a json file with the aeson, bytestring and text libraries.
Features parallax scrolling.
Basic enemy AI.