## Why have a formatter?

The formatter has a few goals, in order of descending priority:

1.  **Produce consistently formatted code.** Consistent style improves
    readability because you aren't distracted by differences in style between
    different parts of a program. It makes it easier to contribute to others'
    code because their style will already be familiar to you.

2.  **End debates about style issues in code reviews.** This consumes an
    astonishingly large quantity of very valuable engineering energy. Style
    debates are time-consuming, upset people, and rarely change anyone's mind.
    They make code reviews take longer and be more acrimonious.

3.  **Free users from having to think about and apply formatting.** When
    writing code, you don't have to try to figure out the best way to split a
    line and then painstakingly add in the line breaks. When you do a global
    refactor that changes the length of some identifier, you don't have to go
    back and rewrap all of the lines. When you're in the zone, you can just
    pump out code and let the formatter tidy it up for you as you go.

4.  **Produce beautiful, readable output that helps users understand the code.**
    We could solve all of the above goals with a formatter that just removed
    *all* whitespace, but that wouldn't be very human-friendly. So, finally,
    the formatter tries very hard to produce output that is not just consistent
    but readable to a human. It tries to use indentation and line breaks to
    highlight the structure and organization of the code.

    In several cases, the formatter has pointed out bugs where the existing
    indentation was misleading and didn't represent what the code actually did.
    For example, automated formatted would have helped make Apple's
    ["gotofail"][gotofail] security bug easier to notice:

    ```c
    if ((err = SSLHashSHA1.update(&hashCtx, &signedParams)) != 0)
        goto fail;
        goto fail;
    if ((err = SSLHashSHA1.final(&hashCtx, &hashOut)) != 0)
        goto fail;
    ```

    The formatter would change this to:

    ```c
    if ((err = SSLHashSHA1.update(&hashCtx, &signedParams)) != 0)
        goto fail;
    goto fail; // <-- now clearly not under the "if".
    if ((err = SSLHashSHA1.final(&hashCtx, &hashOut)) != 0)
        goto fail;
    ```

[gotofail]: https://gotofail.com/

## I don't like the output!

First of all, that's not a question. But, yes, sometimes you may dislike the
output of the formatter. This may be a bug or it may be a deliberate stylistic
choice of the formatter that you disagree with. The simplest way to find out is
to file an [issue][].

[issue]: https://github.com/dart-lang/dart_style/issues

Now that the formatter is pretty mature, it's more likely that the output is
deliberate. If you still aren't happy with what it did to your code, the
easiest thing you can do is tweak what you send it. While the formatter
tries to make *all* code look great, there are trade-offs in some of the
rules. In those cases, it leans towards making more common idioms look better.

If your code ends up looking bad, your code may be off the beaten path.
Usually hoisting an expression up to a local variable or taking a big lambda
out and making it a named function is all that's need to get back to a happy
place.

## Why can't I configure it?

The formatter supports very few tweakable settings, by design. If you look up at the list of priorities above, you'll see configurability goes directly against the first two priorities, and halfway against the third (you have to think about it, but not apply it).

This may be surprising, but the goal of dartfmt is not to automatically make your code look the way *you like*. It's to make everyone's Dart code look *the same*. The primary goal of dartfmt is to improve the quality of the Dart ecosystem. That transitively improves the live's of each Dart developer as well—you get more code to reuse, more consistent code, it's easier to read and contribute to each other's code, etc. But it does that at the expense of individual preference.

It requires you to buy in to the idea that a consistent ecosystem is more valuable than anyone's individual formatting preferences. Or, another way to say that is that no one's individual formatting style is measurably better enough than what dartfmt produces to compensate for the costs of inconsistency and having to argue over what your team's house style should be.

If you don't buy that, that's OK. It just means dartfmt probably isn't the right tool for you.

## How stable is it?

You can rely on the formatter to not break your code or change its semantics.
If it does do so, this is a critical bug and we'll fix it quickly.

The formatter is used every day inside Google on millions of lines of Dart code.
This means both that it is very heavily vetted and also that it doesn't change
very often—we don't want to cause unnecessary churn to all of that code without
good reason.

The rules the formatter uses to determine the "best" way to split a line may
change over time, mostly in complex cases. We don't promise that code produced
by the formatter today will be identical to the same code run through a later
version of the formatter. We do hope that you'll like the output of the later
version more.

## How does it work?

I wrote a long article about how the formatter is implemented [here][how].

[how]: http://journal.stuffwithstuff.com/2015/09/08/the-hardest-program-ive-ever-written/

## Why can't I tell the formatter to ignore a region of code?

Even a really sophisticated formatter can't beat a human in *all* cases. Our
semantic knowledge of the code can let us show more than the formatter can. One
escape hatch would be to have a comment telling the formatter "leave this
alone".

This might help the fourth goal above, but does so at the expense of the first
three. We want code that is *consistent* and we want you to stop thinking about
formatting. If you can decide to turn off the formatter, now you have regions
of code that are inconsistent by design.

Further, you're right back into debates about how the code in there should be
formatted, with the extra bonus of now debating whether or not that annotation
should be used and where. None of this is making your life better.

Yes, *maybe* you can hand-format some things better than the formatter. (Though,
in most cases where users have asked for this, I've seen formatting errors in
the examples they provided!) But does doing that really add *enough* value to
make up for re-opening that can of worms?

## Why isn't this function or collection indented enough?

In most cases, a function expression or a multiline collection literal's body is
indented relative to the containing statement, not relative to the expression
nesting where it appears. This style was inherited from [Google's JavaScript
style guide][js style] where it seems to work well.

[js style]: https://google.github.io/styleguide/javascriptguide.xml?showone=Code_formatting#Code_formatting

It is so natural in most code that you probably don't even notice it:

```dart
argParser.addAll([
  "--help",
  "--mode",
  "debug"
]);
```

```dart
test("adds two numbers correctly", () {
  expect(1 + 2, equals(3));
});
```

But the same behavior kicks in even when the body is contained in an expression
that has other splits:

```dart
configure(
    debugStuff: false,
    optimizeStuff: true,
    removeExtraStuff: false,
    thingsToInclude: [
  "widgets",
  "gadgets",
  "doodads",
  "doohickeys"
]);
```

Here, the indentation of the list body is less than the `thingsToInclude:`
parameter that it applies to, which breaks the general guideline that
indentation should reflect nesting depth.

We could always indent relative to the surrounding expression, but that also
leads to bad output in many cases:

```dart
group("this description is too long"
    "too fit in one line",
    () {
      // 1000 lines of annoyingly indented test code...
    });
```

Both indentation styles are useful in different places, so the formatter
supports both and tries to choose the best based on the context where the body
appears. The rules here are fairly subtle, and take into account method chains,
other arguments in the argument list, etc. There doesn't appear to be a *simple*
rule that makes all code look good and the heuristics it uses aren't perfect. It
does its best.

## Why does the formatter mess up my collection literals?

Large collection literals are often used to define big chunks of structured
data, like:

```dart
/// Maps ASCII character values to what kind of character they represent.
const characterTypes = const [
  other, other, other, other, other, other, other, other,
  other, white, white, other, other, white,
  other, other, other, other, other, other, other, other,
  other, other, other, other, other, other, other, other,
  other, other, white,
  punct, other, punct, punct, punct, punct, other,
  brace, brace, punct, punct, comma, punct, punct, punct,
  digit, digit, digit, digit, digit,
  digit, digit, digit, digit, digit,
  punct, punct, punct, punct, punct, punct, punct,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, brace, punct, brace, punct, alpha, other,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, brace, punct, brace, punct
];
```

The formatter doesn't know those newlines are meaningful, so it wipes it out
to:

```dart
/// Maps ASCII character values to what kind of character they represent.
const characterTypes = const [
  other,
  other,
  other,

  // lots more ...

  punct,
  brace,
  punct
];
```

In many cases, ignoring these newlines is a good thing. If you've removed a few
items from a list, it's a win for the formatter to repack it into one line if
it fits. But here it clearly loses useful information.

Fortunately, in most cases, structured collections like this have comments
describing their structure:

```dart
const characterTypes = const [
  other, other, other, other, other, other, other, other,
  other, white, white, other, other, white,
  other, other, other, other, other, other, other, other,
  other, other, other, other, other, other, other, other,
  other, other, white,
  punct, other, punct, punct, punct, punct, other, //          !"#$%&´
  brace, brace, punct, punct, comma, punct, punct, punct, //   ()*+,-./
  digit, digit, digit, digit, digit, //                        01234
  digit, digit, digit, digit, digit, //                        56789
  punct, punct, punct, punct, punct, punct, punct, //          :;<=>?@
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha, //   ABCDEFGH
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, brace, punct, brace, punct, alpha, other, //   YZ[\]^_'
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha, //   abcdefgh
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, alpha, alpha, alpha, alpha, alpha, alpha,
  alpha, alpha, brace, punct, brace, punct  //                 yz{|}~
];
```

In that case, the formatter is smart enough to recognize this and preserve your
original newlines. So, if you have a collection that you have carefully split
into lines, add at least one line comment somewhere inside it to get it to
preserve all of the newlines in it.

## Why does the formatter only touch whitespace by default?

Initially, the formatter had a simple, restricted charter: rewrite *only the
non-semantic whitespace of your program.* Make absolutely no other changes to
your code. This makes it more reliable to run the formatter automatically in
things like presubmit scripts where a human does not vet the output.

This is still the default mode that dartfmt runs in because it is the safest and
least intrusive. With the addition of `--fix` (and the associated specific flags
for each fix), dartfmt can make some non-whitespace changes to modernize your
code like removing the now-unneeded `new` keyword.

We will likely expand this to include other fixes, but many fixes are more
challenging than they appear:

* If we add curlies to the body of an `if` that doesn't fit on one line, do we
  *remove* them if it *does* fit? What if the user prefers using curly braces on
  all `if`s? If we don't remove them, then it means the formatter's behavior
  isn't reversible. If make the `if` condition longer, then reformat, it may add
  curlies. Then you change it back to the original condition but it doesn't
  remove them, so you aren't back where you started.

* If we alphabetize your imports, what happens to comments in the middle of
  them? What if it appears to be a commented out import? Do we sort it?

* If we change the delimiter characters of your strings, what rules do we use
  to choose between `'` and `"`? Minimum number of escapes needed? Based on the
  contents of the string?

* If we split long string literals so that they fit in the line length, do we
  *unsplit* adjacent ones that *would* fit? What kind of string literal do we use
  when we split or unsplit? How do we handle escaped quotation marks that are
  affected by that choice? Are all of the things we might do here reversible?

These kinds of questions mean many changes should have a human validate the
result. That's a good fit for implementing those as quick fixes in an IDE and
makes them less appropriate for dartfmt. For the latter, users expect to be able
to run it over a large volume of the code and not manually review the output.

## Why did the formatter only format some of my code?

The algorithm the formatter uses to choose where to insert line breaks globally optimizes the entire statement. It has smart heuristics so that it can do this quickly for almost all code, but the worst-case behavior is exponential in the length of the statement. In order to avoid locking up the entire formatter for who knows how long, it has a sanity check where it will only try a maximum number of solutions before it gives up and picks the best it found so far.

If you see output where the beginning of a statement was formatted and then the rest runs onto one giant long line, you probably hit this limit. It typically involves a long chain of cascade expressions, each of which is complex and often contains nested collections or function literals.

In most cases, the code in question packs so much into one statement that it's also hard for a *human* to read. Splitting it into multiple shorter statements typically makes it easier on the formatter and easier on the human reader, so that's a good workaround.

Still, the formatter's job is to do the best it can with whatever code you give it. I haven't had time to work on it, but I'd like to see if it's possible to improve the heuristics so that it doesn't get stuck in these cases. [This](https://github.com/dart-lang/dart_style/issues/573) is the relevant tracking issue. If you run into this bug on your own code, it would help me if you could add a comment there containing the full statement for the code it failed to format.
