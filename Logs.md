## ${\color{lightgreen}Log \space files \space path}$
Every os as a `My Documents` folder.<br>
Look for `app_name/app_version/`.<br>
The application name and version can be changed within Unity settings.

***

## ${\color{lightgreen}Script \space in \space charge}$
`DataSaver.cs` is a singleton that is in charge of logging everything.
This is the script you need to modify if you need more fonctionality.

***

## ${\color{lightgreen}How \space to \space log \space something}$
Just call `DataSaver.Instance.Log("my_message")`.<br>
You don't have to worry as the script is not a Monobehaviour and is a singleton.
Unity won't be able to free it until the application is closed.
