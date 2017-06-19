# Methods

## `btnQuit_Click()`

```cs
private void btnQuit_Click(object sender, EventArgs e)
```

Reacts when user clicks on [[btnQuit|FormMain-UI#btnquit]].

Quits the application.


## `listBox_SelectedIndexChanged()`

```cs
private void listBox_SelectedIndexChanged(object sender, EventArgs e)
```

Reacts when the user selects another element of [[listBox|FormMain-UI#listbox]].

Changes the `Text` property of [[lblSign|FormMain-UI#lblsign]].

## `cbCategory_SelectedIndexChanged()`

```cs
private void cbCategory_SelectedIndexChanged(object sender, EventArgs e)
```

Reacts when the user selects another category.

Applies filter on list.


## `searchbox_TextChanged()`

```cs
private void searchbox_TextChanged(object sender, EventArgs e)
```

Reacts when the user types in / changes the text in [[searchbox|FormMain-UI#searchbox]].

Applies filter on list.

## `FormLoad()`

```cs
private void Form_Load(object sender, EventArgs e)
```

Reacts when FormMain is ready.

Registers the global shortcut.

## `Form_FormClosing()`

```cs
private void Form_FormClosing(object sender, EventArgs e)
```

Reacts when FormMain gets closed.

Unregisters the global shortcut.

## `listBox_KeyDown()`

```cs
private void listBox_KeyDown(object sender, KeyEventArgs e)
```    

Reacts when the user presses a key on the [[listBox|FormMain-UI#listbox]].

Calls KeyControl() with the given key to decide on the following action.

## `searchbox_KeyDown()`

```cs
private void searchbox_KeyDown(object sender, KeyEventArgs e)
```    

Reacts when the user presses a key on the [[searchbox|FormMain-UI#searchbox]].

Calls KeyControl() with the given key to decide on the following action.
