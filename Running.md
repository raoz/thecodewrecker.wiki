# Running CodeWrecker

1. Download the latest `codewrecker-*.zip` from [Releases](https://github.com/raoz/thecodewrecker/releases) and unzip it.
2. With a Java runtime **that includes JavaFX** installed (the GUI is JavaFX; for example Zulu or Liberica "JDK/JRE + FX" builds, or Oracle Java 8), run from inside the unzipped folder:

   ```
   java -jar thecodewrecker.jar
   ```

   The console version needs no JavaFX: `java -cp thecodewrecker.jar CUI.CodeWrecker`.

The frequency and Markov tables next to the jar are what it uses to score candidate decryptions; their sources live in [`data/`](https://github.com/raoz/thecodewrecker/tree/master/data) in the repository.

CodeWrecker breaks Caesar (shift) ciphers for English and Estonian text. Letters with diacritics (ä, õ, ü) are not handled correctly.
