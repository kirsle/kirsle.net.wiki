Rough draft of a comparison of features between my RiveScript language and Wilcox's ChatScript. To be transcribed at some point into a page on rivescript.com.

**Disclaimer:** This is probably an incomplete list, based on some ChatScript related articles found at the following locations:

* [Beyond AIML: Chatbots 102](http://www.gamasutra.com/view/feature/132155/beyond_aiml_chatbots_102.php)
* [ChatScript Wiki - Basic User Manual](http://chatscriptwiki-chatscript.rhcloud.com/index.php/Basic_User_Manual)

**In general:** ChatScript is a more sophisticated scripting language capable of more Turing-complete-like functionality, whereas RiveScript is a parsed, line-delimited language. ChatScript can combine all of its various rules in complicated ways that RiveScript can't compete with. However, a lot of those core building blocks have equivalents in RiveScript and other things, like WordNet rules, could be used in RiveScript without the need to bolt on an external library.

A converter program could be written to translate RiveScript into ChatScript, but not the other way around. ChatScript is capable of complicated replies that can't be represented equally in RiveScript.

- - -

**Comparison of features that are similar in both languages.**

* **Fundamental Matching Differences**
  * Pattern matching:
    * RiveScript, like AIML, matches patterns against user input from start to end. Use prefix or postfix wildcards to leave one or both ends of the pattern open.
    * ChatScript on the other hand uses keyword matching, where a pattern exists anywhere in the input message, equivalent to using `+ [*] pattern [*]` for all your patterns in RiveScript.

* **Word lists, aliases, synonyms**
  * RiveScript: `! array name = list of aliased words` / `+ @name`
    * Maps an array of words (phrases supported too) to a name.
  * ChatScript: `synonym: ~movie (film video)` / `?: s: (Aliens AND ~movie) I have seen the movie Aliens.`
  * ChatScript: `concept: ~baseball [strike umpire ball bat base]`
    * Functionally the same as in RiveScript.
    * ChatScript can embed concepts within concepts, like `concept: ~food [~meat ~dessert lasagna ~vegetables ~fruit]`; RiveScript can not.

* **Topics**
  * RiveScript: `> topic name`
    * RiveScript topics, like AIML's, are capturing -- the user cannot match a trigger that exists outside of their current topic.
  * ChatScript: `topic: ~NAME [aliases go here]`
    * CS topics are automatic (the topic name or its aliases may pull the user into that topic), and if no patterns match in that topic, other topics or if all else fails, a topic for gambits to steer the conversation in another direction.

* **Wildcards: zero-or-more**
  * RiveScript: `+ [*] keyword [*]`
    * A wildcard becomes zero-or-more by enclosing it in the "optionals" brackets.
  * ChatScript: `?: (when * you * home) I go home tomorrow`
    * The asterisk wildcard `*` is zero-or-more, whereas in RiveScript it's one-or-more by default.

* **Wildcards: one-or-more**
  * RiveScript: `+ say *`
    * Asterisk wildcards (`*`) match one-or-more words.
  * ChatScript: `?: (when *1 you *1 home) I went home yesterday`
  * ChatScript: `?: (you *~2 go *~2 home) I often go to that home.`
    * Supports wildcards that match a precise number of words (`*3` matches exactly three words)
    * Supports maximum ranged wildcards (`*~2` matches zero to two words)
    * Does not support minimum/maximum ranges? (`*2~4` for two-to-four words, or `*1~n` for one-or-more?)

* **Match Variables**
  * RiveScript: `- Nice to meet you, <star>.`
    * All wildcards and choices/alternatives are captured in `<star1>...<starN>`
  * ChatScript: `?: (do you eat _~meat) No, I hate _0.`
    * Parts must be explicitly made captuable with an `_` prefix, and are available in `_0..._19`
    * In the captured output you, by default, get the canonical word form. Use e.g. `'_0` to get the raw form.

* **User Variables**
  * RiveScript: `- <set name=<star>>Hello <get name>.`
    * Variable setting is done embedded within the `<tag>` brackets.
  * RiveScript: `- <add age=1>`
    * Can only do one mathy operation at a time, `<add>, <sub>, <mult>, <div>`
  * ChatScript: `s: (I eat _*1 >) $food = '_0 I eat oysters.`
    * Variable setting is done automatically (e.g. the text part of the reply comes immediately after the variable expression is finished). It's advisable to spread your reply across multiple lines for readability.
    * `$myvalue = $foo + 20 * 5 / 59 This is normal output after the assignment.`
    * ChatScript can do complicated mathematic expressions in one go.

* **Sentence boundaries**
  * RiveScript: `+ [*] what is an elephant`
    * RS matches full messages by default, so use a wildcard at one end to anchor the match.
  * ChatScript: `u: (what is an elephant >) An elephant is a pachyderm.`
  * ChatScript: `u: (roses < I like) I like roses too.`
    * The first example is functionally identical to the RS example.
    * The second example though is unique. The `<` actually resets the search position to the left, so it matches the pattern "I like roses" but not "You know I like roses"
      * RiveScript equivalent? `+ i like [*] roses [*]` :confused:

* **Choices**
  * RiveScript: `+ what is your (home|office|cell) phone number`
  * ChatScript: `?: (you [swim ride fish]) I do.`
  * ChatScript: `?: (you [eat ingest "binge and purge" (feed my face)] *~2 meat) I love meat.`
    * Functionally the same. RiveScript example of that last one:
    * `+ you (eat|ingest|binge and purge|feed my face) * meat`

* **Optional Words**
  * RiveScript: `+ how hot is # [degree|deg] fahrenheight`
  * ChatScript: `?: (how hot is ~number {degree deg} Fahrenheit) Sounds hot.`

* **Randomized Output**
  * RiveScript: `- {random}hello.|hi|hey{/random} Are you going to {random}dance|swim|eat{/random} anytime soon?`
  * ChatScript: `?: (hi) [hello.][hi][hey] Are you going to [dance][swim][eat] anytime soon?`

* **Rejoinders/conversation callbacks**
  * RiveScript:

    ```
    + knock knock
    - Who's there?

    + *
    % who is there
    - <sentence> who?

    + *
    % * who
    - Haha! <sentence>! That's funny!
    ```

    * Funtionally the same as ChatScript, but is more spread out across the source code.

  * ChatScript

    ```
    s: ( I like spinach ) Are you a fan of the Popeye cartoons?
        a: ( yes ) I used to watch him as a child. Did you lust after Olive Oyl?
            b: ( no ) Me neither. She was too skinny.
            b: ( yes ) You probably like skinny models.
        a: ( no ) What cartoons do you watch?
            b: ( none ) You lead a deprived life.
            b: ( Mickey Mouse ) The Disney icon.
    ```

    * Functionally the same as RiveScript, but is more concise and easy to read in the source code.

- - -

**Things ChatScript does that RiveScript does not do.**

* **Pattern Matching**
  * Distinguish between statements and questions.
  * RiveScript has no support for "NOT" matching, i.e. having a pattern match if a particular word is NOT present in the input message.

* **Unordered Matching << >>**
  * `s: ( I < * love < * birds ) I love birds too.`
  * `s: ( << I birds love >> ) I love birds too.`
  * Matches several keywords, but you explicitly don't care about the order that the words appear.

* **Miscellaneous:**
  * ChatScript can embed synonyms/concepts inside each other; RiveScript can't do this with arrays.
  * Interjections aren't supported in RiveScript.
  * No canonization in RiveScript by default (where you use a canonical word for a pattern, like "dog" and it automagically will match all synonyms); you'd have to explicitly write `+ @dog` for an array you set up in advance.
  * No command support in RiveScript (like ChatScript's `:word` or `:up`, etc.)
  * RiveScript does not auto-format your output (in ChatScript, "I like you?" and "I like you ?" print the same on output).
  * System variables (`%date`, `%hour`, etc.)... some things are not included in RiveScript for the same reasons as mentioned in the [RiveScript vs AIML](http://www.rivescript.com/aiml) list, i.e. they should be up to the botmaster to implement.

- - -

**Parts of Speech**

ChatScript has supports for parts-of-speech built in (nouns, adverbs, numbers, etc.) via their concept system and a collection of default files that ship with the distribution.

These could also be implemented in a RiveScript bot by using arrays, for the most part. One could probably write a script that uses WordNet and generates a `.rive` file that sets up array lists for these things.

* **Numbers:**
  * RiveScript can match numbers in wildcards by using a `#` symbol instead of `*`
  * Example: `+ what is # plus #`
  * Thus no need for a `~number` equivalent to what ChatScript has.

- - -

**Possible feature additions for RiveScript**

Some of the things ChatScript does (that RiveScript doesn't) could be added to RiveScript in a backwards compatible way:

* Support embedding arrays inside other arrays: `! array food = @meat @dessert lasagna @vegetables @fruit`
  * Arrays would be expanded as they are (e.g. spaces vs. pipe separators won't be an issue; the contents of the embedded array will be included verbatim regardless of the separator used in the current `!array` line).
  * Would be recommended for developers to include all such arrays in the same file together, as an error should be raised if an array tries to include another that hasn't yet been discovered by the parser.
* Support ranged wildcards of all types to be up to par with (and surpass?) ChatScript:
  * `*, #, _` will still match one-or-more things.
  * `*3` would match exactly 3 words (`/(.+?){3}`), same for `#` and `_`
  * `*~3` would match one to three words (`/(.+?){1,3}`)
  * `*4~6` would match 4 to 6 words (`/(.+?){4,6}`) -- TBD: does ChatScript do this?

And some maybe's:

* Have something akin to `<rawstar1>` or maybe `<cap1>` (to borrow from SuperScript) that would output the raw captured star, with `<star1>` behaving how it currently does. This is a *maybe* because using UTF-8 mode already accomplishes this with the existing `<star1>` tag, but in UTF-8 mode there's no tag to get the stripped version.
* Add an `<expr>` tag for more arbitrary mathematical expressions? Something like, `<expr target=2 + <get a> * 20 / <get b>>` would be equivalent to `$target = 2 + $a * 20 / $b`