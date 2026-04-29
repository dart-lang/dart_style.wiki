The state of what's going on in the world of dart_style is tracked using [issues][].

Whenever possible, file issues here on GitHub and not on an internal bug tracker. Fewer inboxes makes it easier to avoid losing track of things. If you need, you can sanitize example code by replacing identifiers with equally-long fake ones.

[issues]: https://github.com/dart-lang/dart_style/issues

## Reporting an issue

If the formatter is crashing, please file an issue with the input that causes it to crash and a stack trace if you have one. (It should print a stack trace on failure.)

Otherwise, most formatter bugs are where it runs but produces output you don't like. The input to the formatter is combinatorial and we expect it to produce good output most code. There's no way to validate that exhaustively, so we rely on bug reports.

A good bug report includes:

1. **A complete, syntactically valid, real-world chunk of input code.** You can strip out other extraneous declarations or statements that it formatted correctly, but we want a complete syntactic unit in the context where it appears. The formatter globally optimizes each statement/declaration that it formats, so we need the whole thing.

2. **The output the formatter produced.**

3. **The output you think it should have produced, or a description which parts of the output you don't like.**

If you find an existing issue and you feel confident that your case is a result of the same underlying bug, feel free to report your issue as a comment on that bug. Otherwise, it's fine to file a new issue. The formatter's rules interact in subtle ways, so it can be difficult for an end user to tell which problems are caused by the same corner of the implementation. It's worth having duplicate issues if they give us a bigger set of test cases to work with.

## How issues are triaged

Issues are given one of a couple of main labels:

* [**bug**][bug] - The formatter is crashing, returning invalid data, or otherwise doing something objectively wrong.
* [**enhancement**][enhancement] - A change to the command-line interface or library API.
* [**style**][style] - The formatter runs successfully, but you don't like the output.

[bug]: https://github.com/dart-lang/dart_style/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3Abug

[enhancement]: https://github.com/dart-lang/dart_style/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3Aenhancement

[style]: https://github.com/dart-lang/dart_style/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3Astyle

## How issues are closed

Any issue may be closed and labeled [**as designed**][as designed]. This means formatter is doing what we want it to. The API is behaving correctly and the output is deliberate and desired. You may push back and say that our chosen style is wrong here, and sometimes we can change it. In most cases though, the current output is good enough that it's hard to come up with a big enough improvement to warrant disrupting existing code and users.

[as designed]: https://github.com/dart-lang/dart_style/issues?q=is%3Aopen+is%3Aissue+label%3A%22as+designed%22

When an issue is fixed, it is closed and linked to the commit that fixes it. Otherwise, a comment as to why it's closed will be provided. Usually, this is someone asking the formatter do something out of its scope, like reorder or make substantive changes to code.
