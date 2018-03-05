The `Read` command can be used to get the contents of a page.

## Usage
`nettaB.Read(page)`

`page` - the page you would like to access, if not specified, will target the main page

The read command will return the contents of the page `page`.

## Examples
`print(nettaB.Read("itc"))` - prints out the contents of [http://htwins.net/edit/itc](http://htwins.net/edit/itc) to the console.

***

`file = open("file.txt","w")`

`file.write(nettaB.Read("bean"))`

`file.close()` - saves the contents of [http://htwins.net/edit/bean](http://htwins.net/edit/bean) to the file `file.txt`.

