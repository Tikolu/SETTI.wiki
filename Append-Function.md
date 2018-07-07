`Append` - Get the text on a page.

---
## Usage:
```python
Append(page, text, printOutput=True, sep="\n")
```
**Arguments**:
* `page` - The page to download. (Required Argument)
* `text` - Text to append. (Required Argument)
* `printOutput` - If `True`, "Appended [text] to [page]" will be printed.
* `sep` - This is separates the current text on the page, and the text you are appending.

### Code Example:
```python
Append("chatroom", "Somebody: Hello")
```