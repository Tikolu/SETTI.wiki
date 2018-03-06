The `Save` command can be used to submit text to a page.

## Usage
```python
nettaB.Save(page, content, showOutput)
```

`page` - the page you want to edit, if not specified, will target the main page

`text` - what you want the new content of the page to be

`showOutput` - not required, True by default. if True, will print out `text` to the console

The `Save` command will save the text `text` to the page `page` and print out `text` to the console if `showOutput` is True.
## Examples
```python
nettaB.Save("wasp", "According to all known laws of aviation...")
```

Sets the page [http://htwins.net/edit/wasp](http://htwins.net/edit/wasp)'s contents to "According to all known laws of aviation...".

***

```python
import datetime
nettaB.Save("clock", datetime.datetime.now())
```

Sets the contents of the page [http://htwins.net/edit/clock](http://htwins.net/edit/clock) to the current date and time.

***

```python
promptA = "What page would you like to edit?"
promptB = "What would you like the page's new contents to be?"
promptC = "The page has been saved."

nettaB.Save(input(promptA), input(promptB), False)
print(promptC)
```

Asks the user for the page and contents but tells Netta-B not to output the `text`, as the program has a custom message.