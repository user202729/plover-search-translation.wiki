## Installation

* Install Plover.
* Install this plugin from pip. `pip install plover-search-translation`

## Usage

### Enable the plugin

* It's required to go to Plover configuration, enable the extension plugin.

### Create a dictionary

* Create a new `.jst` dictionary. It will have the content ([about dictionary versions](#about-dictionary-versions)):

   ```json
   {
   "version": 1,
   "search_stroke": "",
   "accept_stroke": "",
   "pick_on_write": false,
   "entries": [
   ]
   }
   ```
   
   * Alternatively, choose an existing JSON dictionary in Plover, right click, then select "Save dictionaries as... ⟶ Create a copy of each dictionary" to convert JSON dictionary to JST (you need a new Plover version to do this)
   * Some dictionaries can also be found at [Dictionaries wiki page](https://github.com/user202729/plover-search-translation/wiki/Dictionaries).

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

### Pick an entry from the dictionary

* Stroke the `search_stroke` defined above to open a dialog. It should look like this.

![Dialog](https://user-images.githubusercontent.com/25191436/121276986-e2a7ed00-c8f9-11eb-94cf-cb1e3906ab45.png)

Then you can use it...

* Type something (such as `alpha`) to filter in the list of entries. At most 20 entries will be displayed.

   The "Description" search box can also be used to search by translation/output.

* Choose "Pick" to select the entry.
* Press Alt+(P, A, E, D, O, C, B) to select the corresponding field/press the corresponding button, like in a typical window.
* (Optional) Press Alt+(0-9) to select a row in the table. If there's no currently highlighted row, the first row is selected.
* Alternatively, **if `pick_on_write` is `true`** (defaults to `false`), typing (stroking) a brief in the *current* dictionary (not necessarily visible on the window) will automatically choose that entry and close the window.

   As a side effect, it means that you cannot use an entry to filter the description.

* To edit an entry in the dialog: Choose the entry, press "Edit", move it to the edit fields, edit the fields then press "Add".

   If the window is closed before the edit finishes, no change is made to the dictionary.


### About dictionary versions

* Dictionary files are always forward-compatible. (which means that dictionaries from older plugin versions can always be used in newer plugin versions)
* However, the same dictionary version may not be usable with older plugin version.
* When dictionaries are saved, they're always updated to the newest version.

### Miscellaneous tips

* The dictionary can be edited in an external editor as well. Reload the dictionary in Plover with Ctrl+R / [Refresh] button.

   `{plover:set_config}` works too. (see https://github.com/openstenoproject/plover/discussions/1340)

* For entries that contain `\n`, refer to [New line cannot be entered in output field · Issue #7](https://github.com/user202729/plover-search-translation/issues/7).
* If you want to make multiple different descriptions for one entry, separate them with `|`. They can be searched by either description.
* Some application automatically defocus the text box when it loses focus, in that case, either
   * Define a stroke that translates to `{plover:plover_search_translation_resend_last}`, then use it, or
   * Install the plugin [plover_last_translation](https://github.com/nsmarkop/plover_last_translation) and use the macro version to repeat the last translation (only works if there's no inbetween stroke)