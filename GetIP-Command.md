The `GetIP` command can be used to see what IP Address last edited a page.

## Usage
```python
nettaB.GetIP(page)
```

`page` - the page you want to get the IP from

The `GetIP` command will return the IP Address of the last editor of a page. If nobody ever edited the page, it will return `no one`.
## Examples
```python
print(nettaB.GetIP("rospa"))
```

Prints the IP Address of the last person who edited [http://htwins.net/edit/rospa](http://htwins.net/edit/rospa) to the console.

***

```python
memory = nettaB.GetIP("scissors")
while memory == nettaB.GetIP("scissors"):
     print("No Change...")
print("Editted by " + nettaB.GetIP("scissors"))
```

Checks if a page has been edited by someone else.

***
```python
userIP = input("What is your IP address?")
while True:
     pageToGet = input("What page would you like to access?")
     pageIP = nettaB.GetIP(pageToGet)
     if pageIP == userIP:
          print(pageToGet + " was last edited by you.")
     elif pageIP == "no one":
          print(pageToGet + " was never edited by anyone.")
     else:
          print(pageToGet + " was last edited by " + pageIP)
```

Asks the user for their IP Address and a page. Then, it says was the site edited by them, or someone else.