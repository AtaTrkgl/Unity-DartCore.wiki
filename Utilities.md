
#### 1.1. Mathd.Average()
This function returns the arithmetic mean of a given `int[]` ,`float[]`, `List<int>`, `List<float>` as a *float*.

Example usage with an array:
``` C#
int[] nums = new int[]{1,6,9,12,7};
float average = Mathd.Average(nums);
Debug.Log(nums); // prints out 7
```

Example usage with a list:
``` C#
List<float> nums = new List<float>(){1f, 6f, 9f, 12f, 7f};
float average = Mathd.Average(nums);
Debug.Log(nums); // prints out 7
```

#### 1.2. Mathd.UnitCirclePositionRadians()
This function takes two arguments, first one is the angle in radians and the second one is the radius with the default value of 1. Returns the position as a `Vector2`.

Example Usage:
``` C#
Vector2 position = Mathd.UnitCirclePositionRadians(Mathf.PI/3, 1f);
Debug.Log(position); // prints out (0.86602540378, 0.5)
```

#### 1.3. Mathd.UnitCirclePositionDegrees()
This function functions same as the `Mathd.UnitCirclePositionRadians()`, however, it uses degrees instead of radians

Example Usage:
``` C#
Vector2 position = Mathd.UnitCirclePositionRadians(60f, 1f);
Debug.Log(position); // prints out (0.86602540378, 0.5)
```

#### 1.4. Mathd.RandomChance() 
This function takes two arguments, a numerator and a denominator. It will return true with a chance of numerator/denominator. The denominators default value is 100. 

Example Usage 1:
``` C#
if (Mathd.RandomChance(30f))
    Debug.Log("You'll get this output 30% of the time");
else
    Debug.Log("You'll get this output 70% of the time");
```
Example Usage 2:
``` C#
if (Mathd.RandomChance(1f, 3f))
    Debug.Log("You'll get this output one thirds of the time");
else
    Debug.Log("You'll get this output two thirds of the time");
```

#### 1.5. Mathd.RandomVector2()
This function will return a random normalized `Vector2`.

Example Usage:
``` C#
Vector2 randVec2 = Mathd.RandomVector2();
```

#### 1.6. Mathd.RandomVector3()
This function will return a random normalized `Vector3`.

Example Usage:
``` C#
Vector3 randVec3 = Mathd.RandomVector3();
```

#### 1.7. Mathd.RandomVector4()
This function will return a random normalized `Vector4`.

Example Usage:
``` C#
Vector4 randVec4 = Mathd.RandomVector4();
```

#### 1.8. Mathd.IsInRange()
This function will check if the given number is inside the provided bounds. It takes three arguments, the first one being the number and the other being the bounds. Order of the bounds does not matter, if they are equal to each other function will check if the number is equal to the bounds.

Example Usage:
``` C#
if(Mathd.IsInRange(5,0,7))
    Debug.Log("5 is inside the given range");
else
    Debug.Log("5 is not inside the given range");
// Out put is "5 is inside the given range"
```

#### 1.9. Mathd.SumList
This function will return the sum of the elements of the given list. It has two overrides, it can take in both a `List<int>` & `List<float>`. Will return a float

Example Usage:
``` C#
List<int> killsPerSession = new List<int>(){3, 5, 15, 1, 0, 5};
float totalKills = Mathd.SumList(killsPerSession);
Debug.Log("Total Kills: " + totalKills.ToString()); 
```

#### 1.10. Mathd.SumArray
Same as the 1.9 but takes an array, has two overrides which are `float[]` & `int[]`.

Example Usage:
``` C#
int[] killsPerSession = new int[]{3, 5, 15, 1, 0, 5};
float totalKills = Mathd.SumArray(killsPerSession);
Debug.Log("Total Kills: " + totalKills.ToString()); 
```

#### 2.1. InputUtilities.IsUsingController
This function returns `true` if there is atleast on controller connected.

Example Usage:
``` C#
if(InputUtilities.IsUsingController())
    Debug.Log("Atleast 1 controller is connected!");
```

#### 2.2. InputUtilities.GetControllers
This function returns a `Dictionary<ControllerType, int>` where each key is a controller type and the values are how many of the coresponding controller is connected.

Example Usage:
``` C#
Debug.Log($"there are {InputUtilities.GetControllers()[ControllerType.Dualshock4]} ps4 controlleres connected.");
```

#### 2.3. InputUtilities.GetMainController
This function will return a `ControllerType` object, which is the main controller.

Example Usage:
``` C#
ControllerType currentController = InputUtilities.GetMainController();
Debug.Log("Current Controller is: " + currentController.ToString());
```

#### 2.4. InputUtilities.ControllerType
This enum contains all the controllers this class will use.

Example Usage:
``` C#
ControllerType currentController = InputUtilities.GetMainController();
Debug.Log("Current Controller is: " + currentController.ToString());
```

#### 2.5. InputUtilities.ControllerKey
This enum contains all the controller keys in a unified fashion. Like `ControllerKey.TopButton` which is Y on a XBox Controller and Triangle on a Dualshock.

#### 3.1. EditorScriptingUtils.HorizontalLine
This method will draw a horizontal line to the inspector, it takes two arguments, first one being the height with the default value of `1f` and the second one being the color with the default value of `Color(.7f, .7f, .7f, 1f)`.

#### 3.2 EditorScriptingUtils.BeginCenter & EditorScriptingUtils.EndCenter
These two methods need each other to work. any `GUILayout` inbetween will be centered horizontally.

Example Usage:
``` C#
EditorScriptingUtils.BeginCenter();
GUILayout.Label("This label is centered horizontally");
EditorScriptingUtils.EndCenter();
```