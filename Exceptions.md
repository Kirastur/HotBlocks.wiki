## HotBlocksException
    public HotBlocksException(String contextName, String errorName, String errorDetailText)
This exception is thrown every time something goes wrong inside the HotBlocks plugin. Mostly this is because the pluging cannot parse the new config on `reload()`.

The exception contains three informational elements:
* The context (rulename)
* A textual name of the error
* An additional parameter (e.g. a nonparseable Regex)

You can simply use `<Exception>.getMessage()` to get a full message String containing all three elements.

## Example
    try {
        hotBlocksAPI.reload();
    } catch (HotBlocksException e) {
        plugin.getLogger().warning("ERROR: " + e.getMessage());
    }


