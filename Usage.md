### Installation

* Install Plover.
* Install this plugin from pip. `pip install plover-search-translation`

### Usage

* Go to Plover configuration, enable the extension plugin.
* Create a new `.jst` dictionary. It will have the content:

```json
{
"search_stroke": "",
"accept_stroke": "",
"entries": [
]
}
```

* Open it in a text editor, and manually edit the `search_stroke` line to (for example) (**must be 1 stroke!**)

```json
"search_stroke": "TKPH-PL",
```

Currently `accept_stroke` is not supported.

* Optionally add the entries such as...

```json
["α", "Greek alpha", []],
["β", "Greek beta", []],
["γ", "Greek gamma", []],
["δ", "Greek delta", []],
["ε", "Greek epsilon", []],
```

Of course it must be valid JSON.

* Stroke the `search_stroke` defined above to open a dialog.

Then you can use it...

* Press Alt+(P, A, E, D, O, C, B) to select the corresponding field, like in a typical window.
* Press Alt+(0-9) to select a row in the table.
* Type something (such as `alpha`) to filter in the list of entries. At most 20 entries will be displayed.
* Choose "Pick" to select the entry.
* Choose "Edit" will **remove** the entry from the dictionary and move it to the edit fields. Edit the fields then press "Add".
* If there's no currently highlighted row, the first row is selected.
* The dictionary can be edited in an external editor as well. Reload the dictionary in Plover with Ctrl+R / [Refresh] button.