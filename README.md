# EQ Legends Big Bank

One big bank window for EverQuest Legends: the slots of every bank bag together, like one large bag.

![Bank window with every bag on its own rows](docs/default-40px.png)

*`default`, 40 pixel slots. Bags with fewer than 50 slots simply end sooner.*

![Bank window in the light skin](docs/default_light-30px-v1.1.png)

*`default_light`, 30 pixel slots.*

![Bank window in the modern skin](docs/default_modern-30px-v1.1.png)

*`default_modern`, 30 pixel slots.*

- Every bag starts at the first column, with a small gap before the next one.
- Each bag's slots rewrap as you resize the window, and all bags scroll together.
- Bank bags, coins and buttons stay in place on the left.
- Clicking a bag on the left still opens that bag in its normal window, so you can use either one.
- Only the bank window changes. The rest of your skin stays as it is.

## Download

Get one zip from the [latest release](../../releases/latest). Pick the skin you use and a slot size:

| Skin | Small slots | Full-size slots |
|---|---|---|
| `default` | `default-30px.zip` | `default-40px.zip` |
| `default_light` | `default_light-30px.zip` | `default_light-40px.zip` |
| `default_modern` | `default_modern-30px.zip` | `default_modern-40px.zip` |

With 30 pixel slots the window can be made narrower (926 pixels instead of 1176).

## Install

1. Open `EverQuest Legends\uifiles`, then the folder of your skin.
2. If it holds an `EQUI_BankWnd.xml`, rename that to `EQUI_BankWnd.xml.stock`. That is your backup. (`default_light` has none.)
3. Unpack the zip into `uifiles`. The file lands in the right skin folder.
4. In game, type `/loadskin default_modern 1`, with the name of your skin. The `1` keeps your window positions.

To undo it, delete the new `EQUI_BankWnd.xml`, take `.stock` off the name of the old one, and load the skin again.

A game update can put the original bank window back. If so, install again.

## Good to know

- The downloads have room for a full bank: 16 bags with 50 slots each, 800 slots. A smaller bag shows only its real slots, and the rest of its two rows stays blank.
- An item that sits directly in a bank spot, without a bag, shows on the left.
- If slots at the bottom are out of line, make the window wider. The game misplaces slots when the grid gets too tall. The smallest window size prevents it on a 1440 pixel high screen; a smaller screen may need more width.

## Fit the window to your own bags (optional)

The downloads work without this. Use `one_bank.py` if you want the slots of all bags in one block without any gaps, which only works when the window is built for your exact bags. It needs Windows and Python 3.12 or newer.

1. Put [`one_bank.py`](one_bank.py) in your EverQuest Legends folder, the one that holds the `uifiles` folder.
2. In game, type `/outputfile inventory`.
3. Open that folder in File Explorer, click the address bar, type `cmd` and press Enter. Then run:

```
py one_bank.py --install default_modern --bags joined
```

4. In game, type `/loadskin default_modern 1`.

Use the name of your own skin: `default`, `default_light` or `default_modern`. The script keeps the original bank window for you, and `py one_bank.py --remove default_modern` puts it back.

Add `--size 40` for full-size slots. Leave out `--bags joined`, or use `--bags rows`, to start every bag on its own row. The script remembers both choices.

After changing a bank bag, do steps 2 to 4 again. This time `py one_bank.py` is enough.

To skip step 3, leave `py one_bank.py --watch` running and make an in-game social with these lines:

```
/outputfile inventory
/pause 40
/loadskin default_modern 1
```

## Credits

The slot addresses follow [EQL_VertUI](https://github.com/Simplistik78/EQL_VertUI).

Unofficial fan project, not affiliated with or endorsed by Daybreak Game Company. EverQuest is their trademark, and the bank window files are based on the ones that come with the game.
