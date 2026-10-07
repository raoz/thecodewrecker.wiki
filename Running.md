# Running CodeWrecker

1. Download [codewrecker-0.0.2.zip](https://github.com/raoz/thecodewrecker/releases/download/v0.0.2/codewrecker-0.0.2.zip) and unzip it.
2. With any Java 8+ runtime installed, run from inside the unzipped folder:

   ```
   java -jar thecodewrecker.jar
   ```

The frequency and Markov tables next to the jar are what it uses to score candidate decryptions; their sources live in [`data/`](https://github.com/raoz/thecodewrecker/tree/master/data) in the repository.

CodeWrecker breaks Caesar (shift) ciphers for English and Estonian text. Letters with diacritics (ä, õ, ü) are not handled correctly.
