

### 1. Adding and Removing Language Files
To manage the languages, click "DartCore/Localization/Add or Remove Languages" from the toolbar

![image of the toolbar](https://imgur.com/2Ou4wWZ.png) 

After pressing it, the "*Language File Manager*" will pop up. From there, you can press on the language buttons of your choice to remove it. The section bellow the current languages allows you to add new languages to your project easly. There are 4 fields to fill to create a add a new language.
1. "Language to add" : Language to add
2. "File Name" : Name of the file where the data will be stored (don't specify the extention like .txt or .csv
3. "Language Name" : The name of the language in that language (Deutch for German, Türkçe for Turkish)
4. "Language Error Message" : The error message in that language in case something goes wrong

![image of the Language File Manager](https://imgur.com/KXi8VY1.png)


### 2. Adding, Removing and Editing Keys
To add, remove or edit keys we need to access the *Key Editor* window. for that click "DartCore/Localization/Key Editor" from the toolbar

![image of the toolbar](https://imgur.com/2Ou4wWZ.png) 

When you first open the *Key Editor* you'll get a screen with a text area and a button, in that text area you can either write a new key and press the *"Add new Key"* button or search for an existing key and edit its values.

![image of the Key Editor](https://imgur.com/jVWKD0t.png)

To check which keys have been localized you can open the *"Key Browser"* via "DartCore/Localization/Key Browser". There you can search for keys and see which ones localized to which languages. Green means localized, while red means the opposite.

![image of the Key Browser](https://imgur.com/GYHeYpL.png)


### 3. Scripting

#### 3.1 Localizator.GetCurrentLanguage()
This function returns the current language.

Example Usage:
``` C#
SystemLanguage currentLanguage = Localization.GetCurrentLanguage();
```


#### 3.2 Localizator.GetString()
This function is used for getting the localized value of a given key. It has 2 overloads:
- `GetString(string key, bool returnErrorString = true)`
- `GetString(string key, SystemLanguage language, bool returnErrorString = true)`

if the parameter *returnErrorString* is set to *true* the function will return the value of the *"lng_error"* key if the given key is invalid or not localized in the current language. If it is set to *false*, it will return and empty string(`""`) instead of an error message.

Example Usage for getting the value of the *"test_key"* key in the current language:
``` C#
string value = Localization.GetString(test_key);
```
getting the same value in French:
``` C#
string value = Localization.GetString(test_key, SystemLanguage.French);
```

#### 3.3 Localizator.UpdateLanguage()
This function is used for changing the current language. It takes one argument which is the desired language. If that language is available it will return *true* and change the language, however, if the language is not available, it will return *false*.

Example Usage for changing the language to Turkish:
``` C#
Localizator.UpdateLanguage(SystemLanguage.Turkish);
```

#### 3.4 Localizator.SetLanguageAccordingToSystem()
This function will set the current language to the systems language if it is available.

Example Usage:
``` C#
Localizator.SetLanguageAccordingToSystem();
```


#### 3.5 Localizator.GetAvailableLanguages()
This function returns and array of *SystemLanguage*s which contains the languages available for use.

Example Usage:
``` C#
SystemLanguage[] languages = Localizator.GetAvailableLanguages();
```

#### 3.6 Localizator.GetLanguageCount()
This function returns the number of languages available for use.

Example Usage:
``` C#
int languageCount = Localizator.GetLanguageCount();
SystemLanguage[] languages = Localizator.GetAvailableLanguages();

if (languageCount == languages.Length)
    Debug.Log("Yes");
else
    Debug.Log("No");
    
//Output is Yes
```

#### 3.7 Localizator.GetCurrentLanguageFiles()
This function returns a *string* array that contains the names of the current languages' file names.

Example Usage:
``` C#
string[] currentLanguageFiles = Localizator.GetCurrentLanguageFiles();
```

#### 3.8 Localizator.DoesContainKey()
This function returns a *boolean* which will be *true* if the key file contains the given key, it will return *false* otherwise.

Example Usage:
``` C#
bool doesContainTestKey = Localizator.DoesContainKey("test_key");
```

#### 3.9 Localizator.GetKeys()
This function returns *string* array which contains every key available.

Example Usage:
``` C#
string[] keys = Localizator.GetKeys();
```

#### 3.10 Localizator.CreateLanguage()
This function is used for creating a new language file. It should be used in editor, not in game. It is strongly recommended to use the method showed in the **1.1** section to add a new language. However, if you need to add a new language programmatically you can use this function. The function itself takes 4 arguments with the following order:
1. "language" : Language to add
2. "fileName" : Name of the file where the data will be stored (don't specify the extention like .txt or .csv
3. "lngName" : The name of the language in that language (Deutch for German, Türkçe for Turkish)
4. "lngErrorMessage" : The error message in that language in case something goes wrong

Example Usage:
``` C#
Localizator.CreateLanguage(SystemLanguage.English, "en", "English","Localization Error");
```

#### 3.11 Localizator.RemoveLanguage()
This function is used for creating a new language file. It should be used in editor, not in game. It is strongly recommended to use the method showed in the **1.1** section to add a new language. However, if you need to add a new language programmatically you can use this function. The function itself takes 1 argument:
1. "language" : Language to remove

Example Usage:
``` C#
Localizator.RemoveLanguage(SystemLanguage.English);
```

#### 3.12 Localizator.RefreshAll()
This function refreshes all references to key and language files. After editing the files, this function is required for everything to work correctly.

Example Usage:
``` C#
Localizator.RefreshAll();
```

#### 3.13 Localizator.OnLanguageChange
This event is raised when the language is changed. This can be used to call a certain function on language change.

Example Usage:
``` C#
private string value = "";
private string key = "test_key";

private void Start()
{
   UpdateValue();
   // UpdateValue function will be called everytime the language is changed.
   Localizator.OnLanguageChange += UpdateValue;
}

private void UpdateValue()
{
   value = Localizator.GetString(key);
}
```
