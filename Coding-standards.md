While there is a lot of old "cowboy" code in the project, I'd like to introduce some coding standards for this project:

* All classes intended for public use should have correct JavaDoc and passing JUnit tests
* JUnit tests should use AssertJ
* The scope of methods, classes and interfaces should be as small as possible
* Interfaces should not use redundant modifiers, e.g. interface methods should not have a `public` modifier etc
* Methods should be "general" in their the arguments (e.g. using `Function` rather than `F1` if possible) and "specific" in their return type (e.g. instead of `__<List.µ,T>` a method should return `List<T>`).
* Type-class instances should use interfaces when possible, and should be modular (e.g. instead of implementing everything in a `FooMonad`, factor out a `FooFunctor`, `FooApplicative`...). The underlying type should provide the sub-interfaces as well (which makes e.g. testing easier)
* Methods implemented in type-class instances (like `map` or `bind`) should delegate to methods of the underlying type when possible.
* HighJ classes and interface should be convenient to use with the standard Java API, so try to implement standard interfaces like `Iterable`, `Comparator`, `Supplier` etc. when possible 
* If possible, the package structure should follow roughly the Haskell module structure.
  