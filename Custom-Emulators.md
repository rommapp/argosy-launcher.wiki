# Custom Emulators

Argosy knows many emulators by name: how to launch them, and where they keep saves and save states. For an emulator it doesn't know yet, you can describe it yourself in a small file, and Argosy then launches it, lists it in the emulator picker, and syncs its saves like a built-in one.

Custom emulator files live in the **Argosy/emulators** folder on your device's shared storage. Argosy needs **All files access** to read that folder (see [Storage and Paths](Storage-and-Paths)).

## Making one from the app picker

1. Open **Settings > Platforms > [Platform] > Emulator > Other app...**, or **Other app...** in a game's emulator picker.
2. Check **Save as a custom emulator** at the top of the list.
3. Pick the emulator's app.

Argosy writes a file for that app in **Argosy/emulators**, picks it as the emulator, and shows where the file was saved. The emulator now shows **Installed · Custom** in the emulator picker.

The file starts with Argosy's best guess at where that platform's emulators keep saves. If your emulator keeps them somewhere else, set **Save Path** on the platform's **Storage & Sync** page, or edit the file.

## Checking your files

**Settings > Platforms > Custom Emulators** lists every file in the folder: the emulators it added, or what is wrong with it. **Reload** reads the folder again after you change a file. A problem that concerns one platform also shows on that platform's **Storage & Sync** page.

Argosy reads the folder when it starts and when Settings opens, so a file you add or change on a computer is picked up the next time you open Settings.

## What a custom emulator can do

A custom emulator can only add an emulator Argosy doesn't already know. Argosy turns a file down, and says why on the **Custom Emulators** page, when:

- its id doesn't start with `custom-`, or matches one Argosy already uses;
- it names an app Argosy already supports built in;
- it keeps saves outside shared storage or the emulator's own Android/data folder;
- it uses a save type that doesn't belong to its platform.

## When Argosy adds the emulator itself

If a later Argosy update supports your emulator built in, your file shows **is not needed** on the **Custom Emulators** page and on that platform's **Storage & Sync** page. Choose the built-in emulator for the platform and delete the file. Saves you already synced stay on your RomM server, and the built-in emulator picks them up.

## Writing a file by hand

The full list of fields, the save types each platform accepts, and examples are in the [custom emulator reference](https://github.com/rommapp/argosy-launcher/blob/main/docs/custom-emulators.md). A text editor that understands JSON Schema can check a file while you write it; the reference shows how.
