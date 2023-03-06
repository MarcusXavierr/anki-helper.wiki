# Configuring Anki Helper
It is possible to pass configuration data to Anki Helper in two ways: the first is by passing it via the flags of each command specifically, and the second is by adding a file called .anki-config.toml to your home folder and putting the configuration there. Since the second option is simpler, we will follow it in this tutorial. If you want to see the configuration options via flags, simply use the help command, e.g., anki-helper help.

## Configuring Anki Helper via Configuration File
Copy the code below and paste it into a file called .anki-config.toml. You'll need to replace "path/to/file" with actual paths to files you've created. The file extension doesn't matter; I create txt files.

```toml
# *Paths to the files that Anki Helper will use*
# File where Anki Helper will save the words you are adding
new-words-file-path="path/to/file"

# File to add words that you've already added to Anki
trash-file-path="path/to/file"

# File to save words that could not be automatically added to Anki (and you'll need to mine manually)
manual-file-path="path/to/file"

# *Anki Configuration*
# Here is the name of the deck where you'll insert the flashcards
deck-name="Default"

# This is the name of the note type that you created earlier
model-name="AnkiModel"

# Number of words to be taken from the new words file to be inserted into Anki
number-of-items=10
```

## Tip for Linux and MacOS users
You can use this command in the shell to create the files that Anki needs to work.

```shell
mkdir -p ~/english-words/

touch ~/english-words/words.txt ~/english-words/learned.txt ~/english-words/manual.txt
```
Then replace the Anki files with these, in the .anki-config.toml file.

```toml
# File where anki-helper will save the words you add
new-words-file-path="~/english-words/words.txt"

# File to add words you've already added to Anki
trash-file-path="~/english-words/learned.txt"

# File to save words that couldn't be added to Anki automatically (and you'll need to mine manually)
manual-file-path="~/english-words/manual.txt"
```