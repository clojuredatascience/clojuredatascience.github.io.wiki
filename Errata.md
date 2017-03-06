Try as we might to avoid errors creeping in, we're only human. Below are the mistakes that we've noticed, or been notified of, since going to print. Please drop us an [email](mailto:henry@henrygarner.com) or [tweet us](http://twitter.com/henrygarner) if you notice any others that belong on this list.

### Chapter 1

  * Page 13: It should be explicitly noted in the text that the variance and standard deviation equations presented are the _population_ versions. Chapter 2 discusses the difference between populations and samples. (Thanks to Alex Goico).
  * Page 14: _xi_ should read _x<sub>i</sub>_. (Thanks to [@edw](https://twitter.com/edw).)
  * Page 15: the five-number summary should be the 0, 0.25, 0.5, _**0.75**_, and 1.0 quantiles. (Thanks to [@edw](https://twitter.com/edw).)
  * Page 17: `ex-1-11` chould call `(bin 5)` instead of `(bin 10)`.
  * Page 39: In the section _Adding columns_, the phrase "Often we'll want to add rows to a dataset instead" should read "Often we'll want to add _columns_ to a dataset instead". (Thanks to [Juraj Martinka](https://twitter.com/martinkajuraj/status/775241272122564608)).

### Chapter 2

  * Page 107: `ex-2-27` returns a *p*-value of 0.0055, not 0.007 as printed in the book.

### Chapter 3

  * Page 148: The equation for R^2 contains `(y - y-hat)` in both the numerator and denominator. The denominator should be `(y - y-bar)` as demonstrated the subsequent code.
  * Page 162: `prediction-interval` function - let binding for `mse` should read `(/ rss dfe)`, not `(/ ssr dfe)` as printed in the book.

### Chapter 4

  * Page 201: "If you test positive, the chances of actually having the disease are 99 / 99, or 50 percent". 99 / 99 should read 99 / 198.
  * Page 207: `ex-4-205` should read `ex-4-34`.
  * Page 207: `bayes-classifier` function should take `data` as final argument. Corrected and updated code [here](https://github.com/clojuredatascience/ch4-classification/blob/0d6cdc041205177118aa403d9dfb00a76f66f4f2/src/cljds/ch4/bayes.clj#L18).
  * Page 214: Although the picture/not picture grouping does indeed lower the entropy of the deck, it doesn't necessarily mean it's the best question to ask. See discussion of weighted entropy and information gain on the subsequent pages. (Thanks to David Iba)

### Chapter 8

  * Page 462: The creator of Minecraft is called Markus Persson, not Marcus as we incorrectly stated. We should have called him [Notch](http://twitter.com/notch) like everyone else.

### Chapter 9

  * Page 477: Data ordered "Jan", "Feb", "Mar" etc. is not ordered alphabetically. We know this really.