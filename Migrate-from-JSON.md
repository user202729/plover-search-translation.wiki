The `plover-search-translation-add-to-dict` command-line script can be used to merge a JSON dictionary into an existing JST dictionary.

**Warning**: avoid overlapping entries (the script will give an error in that situation), and make sure that the order of the dictionaries are not changed/is not important.

Using a commented dictionary format for annotation instead of separate dictionaries
has the advantage of
not having to maintain a lot of dictionaries in Plover's dictionary stack,
as long as you don't intend to turn on/off the dictionaries
(it's possible when the entries do not overlap).

For detailed help, execute in a console

    plover-search-translation-add-to-dict --help

(or `plover -s plover-search-translation-add-to-dict --help` if it doesn't work)