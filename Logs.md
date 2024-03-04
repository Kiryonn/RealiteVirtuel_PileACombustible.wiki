- [Log files path](#log-files-path)
- [Script in charge](#script-in-charge)
- [How to log something](#how-to-log-something)

## Log files path
Every os as a `My Documents` folder.<br>
Look for `app_name/app_version/`.<br>
The application name and version can be changed within Unity settings.

## Script in charge
`DataSaver.cs` is a singleton that is in charge of logging everything.
This is the script you need to modify if you need more fonctionality.

## How to log something
Just call `DataSaver.Instance.Log("my_message")`.

<style>
h2 {
color: blue;
}
</style>