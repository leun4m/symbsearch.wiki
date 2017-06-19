# Attributes

## `const int MOD_ALT`

Stores the hex value of the modifier key `[Alt]`.

## `const int MOD_CONTROL`

Stores the hex value of the modifier key `[Ctrl]`.

## `const int MOD_SHIFT`

Stores the hex value of the modifier key `[⇧]` (Shift).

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

*Returns* the list of Symbs from symbols.xml

## `private void ShowList()`

Adds the given list to [listBox].

## `DeleteList()`

```cs
private void DeleteList()
```

Removes all elements of [listBox].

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


[cbCategory]: (https://github.com/leun4m/symbsearch/wiki/FormMain-UI#cbcategory)
[listBox]: (https://github.com/leun4m/symbsearch/wiki/FormMain-UI#listbox)
