## ${\color{lightgreen}How \space it \space works}$
As of now, `ScriptableObjects` are used to translate everything.

Every language is separated into `Context`.

For example, the main menu has it's own context. Same with the assmbly scene. It doesn't means you have to separate them into scenes tho. For instance, some ui elements can be used in multiple scenes (ex: Exit Dialog), in which case, it is smarter to just give it it's own context too.

Then we have a `Translation` scriptable object that takes all contexts and a flag for the language.

Finally, we have a `TranslationRefs` scriptable object, which only contains an array of translations. (I reconise that there might be a better way)

Note that there is no fallback language yet, so if you want to implement it, please do.

***

## ${\color{lightgreen}Create \space translation \space for \space a \space new \space language}$
First, locate the folder `Assets/ScriptableObjects/Languages/`.

Then create a folder to hold all your contexts. You might want to just copy paste the english folder and rename it. It is also safer in case you forget to translate something as it will contain the english translation by default.

![image](https://github.com/Kiryonn/RealiteVirtuel_PileACombustible/assets/60699390/f979a53e-9971-4410-aad0-e99674f901f6)

Once you finished translating everything, create a `Translation` scriptable object (rclick -> ScriptableObjects/Lang/Translation). Again, you can just copy and paste the english one and replace all Contexts with your own.

Finally, add the file in the list within the inspector of the `TranslationRefs` file.

***

## ${\color{lightgreen}Create \space automatically \space translatable \space text}$
Let's say you want to create a new feature in the game, for example a UI element with some text, a dialog, or pretty much anything that will have to display text. Here is what you'll have to do:

- Make the script of your element inherit `LangUpdatable`, it is itself inheriting from Monobehaviour so you can use all other methods like `Start`, `Awake`, `OnDestroy`...
- If you have some lines of code to put into `Start`, make sure to write `new Start` instead and to write `base.Start();` in it after referencing all your texts that needs to be translated automatically (order is important).
- Same goes with `OnDestroy`, use `new OnDestroy`. Here tho, you can place the `base.OnDestroy();`pretty much anywhere in your own `OnDestroy` method. It will not have any impact whatsoever as long as you write it.
- You will probably have an error if you don't implement the `UpdateLang` method. Most IDEs will let you know and create it automatically, but in case you don't have one that does it, write:
```cs
public override void OnLangUpdated(Translation lang)
{
    // update your texts here
    // note that this is called automatically on the creation of your object thanks to the `base.Start();` mentionned earlier.
}
```
Don't hesitate to look at how it was used in my other scripts to give you some ideas of what you can do with it.

Note that you might have to create a `Context` for your needs, in which case you will have to make it for all other existing language (or just english at least and let other people translate the rest)