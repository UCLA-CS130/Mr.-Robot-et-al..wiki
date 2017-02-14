Here are a list of things to check:


## Consider the PR as a Whole

* Am I the best reviewer for this PR?
* Is CI passing?
    - If not, have them make it pass first!
* Is the feature-branch rebased/up-to-date with respect to `master`?
    - If not, have them rebase it first!
* Is this PR too large?
    - How can it be split up?
* What were they trying to do?
    - What was the motivation?
    - What previous/current work is related to this change?
    - Has any work been deferred to later?
* Is there a simpler way to do this?

## Spare a Thought for the Rest of the Codebase

* What other modules, etc. are affected by this proposed change?
    - Are there API-breaking changes?
    - How does this affect long-term maintainability?
    - How does this affect long-term testability?
* Have the tests been updated?
* Have the comments been updated?
    - Are there any places where comments should be added/edited?
* Has the documentation been updated?

## Sidestep Rabbit Holes

* Is there any unnecessary hand-rolling when a standard construct/library could have been used instead?
* If there is multithreading, have we: 
    - Checked via profiling that concurrency or parallelism is necessary in the first place?
    - Considered using standard library constructs from `<thread>`?
    - Marked what code is thread-safe, thread-compatible, and thread-hostile?
* If manually concurrency handling is necessary, have we: 
    - Considered using `std::lock_guard` in combination with `<mutex>`?
* Is there any unnecessary dynamic allocation?
    - If any dynamic allocation is absolutely necessary, does it use smart pointers like `unique_ptr`?
    - If any dynamic allocation cannot use smart pointers, is *every* `new` call paired with a `delete`?
* Are there any potential errors that have not been handled?

## Encourage Best Practices

* Are there any opportunities to use `const` or other enforcement of invariants?
* Is there any stylistic weirdness from looking at the "split" diff view?
* Are there any stylistic issues?