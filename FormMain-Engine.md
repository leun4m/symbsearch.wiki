# Attributes

## `MOD_ALT`

```cs
const int MOD_ALT
```

Stores the hex value of the modifier key `[Alt]`.

## `MOD_CONTROL`

```cs
const int MOD_CONTROL
```

Stores the hex value of the modifier key `[Ctrl]`.

## `MOD_SHIFT`

```cs
const int MOD_SHIFT
```

Stores the hex value of the modifier key `[⇧]` (Shift).

## `symbols`

```cs
private List<Symb> symbols
```

The list of Symbs which are parsed from the symbols.xml.

## `databaseVersion`

```cs
private short databaseVersion
```

The version of the database (symbols.xml).

# Methods

## `FormMain()`

```cs
public FormMain()
```

The default method for initializing.

## `FilterList()`

```cs
private void FilterList()
```

Filters symbols by the given category and search-text.

## `SetAutoCompletion`

```
private void SetAutoCompletion()
```

Enables the shortcut `[Ctrl]`+`[⇽]` to remove whole word.

## `MakeList()`

```cs
private List<Symb> MakeList()
```

Reads and parses symbols.xml.

*Returns* the list of Symbs from symbols.xml.

## `ShowList()`

```cs
private void ShowList()
```

Adds the given list to [[listBox|FormMain-UI#listbox]].

## `DeleteList()`

```cs
private void DeleteList()
```

Removes all elements of [[listBox|FormMain-UI#listbox]].

## `GetCats()`

```cs
private List<string> GetCats()
```

*Returns* all categories of the list of symbols.

Adds automaticaly an "all"

## `ShowCats()`

```cs
private void ShowCats(List<string> cats)
```

Adds the given `cats` to [[cbCategory|FormMain-UI#cbcategory]].

## `RemoveDoubles()`

```cs
private List<string> RemoveDoubles(List<string> l)
```

*Returns* the given List of strings without doubles.

## `WndProc()`

```cs
protected override void WndProc(ref Message m)
```

Method for the global shortcut to mini-/maximize.

## `MiniForm()`

```cs
private void MiniForm()
```

Minimizes FormMain.

## `ShowForm()`

```cs
private void ShowForm()
```

Shows FormMain.

## `KeyControl()`

```cs
private void KeyControl(KeyEventArgs e)
```

The eventHandler for key-actions.

## `NextElement()`

```cs
private static void NextElement(ListBox a) {}
private static void NextElement(ComboBox a) {}
```

Selects the next element of the given box.
If the last is selected currently, it will select the first.

## `PrevElement()`

```cs
private static void PrevElement(ListBox a) {}
private static void PrevElement(ComboBox a) {}
```

Selects the previous element of the given box.
If the first is selected currently, it will select the last.

## `ChooseSymb()`

```cs
private void ChooseSymb()
```

Copies the selected symbol to clipboard and minimzies the form.
