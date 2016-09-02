When using data-binding for controls it is possible to automatically select the default control for a property. 

## Singular properties ##

Controls for singular properties are rendered based on the property type, defaults are shown below:

| Property Type | Resulting Control (Create Mode) | Resulting Control (Read Mode) |
| ------------- | ------------------------------- | ----------------------------- |
| Boolean       | Checkbox                        | Checkmark                     |
| String        | Textbox                         | Label                         |
| Integer       | Textbox                         | Label                         |
| Double        | Textbox                         | Label                         | 
| DateTime      | Calendar                        | Label                         |
| Timespan      | Timebox                         | Label                         |

It is possible to override the defaults. 

## Collections and lists ##
## Hierarchically constructed properties ##
For properties which are meant to be hierarchical the IHyrachical interface should be implemented or the IsHyrachical attribute should be applied to the property. 