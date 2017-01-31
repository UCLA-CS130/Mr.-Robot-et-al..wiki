Here are a list of things to check:

* Am I the best reviewer for this PR?
* Is this PR too large?
    - How can it be split up?
* Is there a simpler way to do this?
* What other modules, etc. are affected by this proposed change?
    - Are there API-breaking changes?
    - How does this affect long-term maintainability?
    - How does this affect long-term testability?
* Have the tests been updated?
* Have the comments been updated?
    - Are there any places where comments should be added/edited?
* Has the documentation been updated?
* Is there any unnecessary hand-rolling when a standard construct/library could have been used instead?
* Is there any unnecessary dynamic allocation?
    - If any dynamic allocation is absolutely necessary, does it use smart pointers like `unique_ptr`?
    - If any dynamic allocation cannot use smart pointers, is *every* `new` call paired with a `delete`?
* Are there any potential errors that have not been handled?
* Is there any stylistic weirdness from looking at the "split" diff view?
* Are there any stylistic issues?