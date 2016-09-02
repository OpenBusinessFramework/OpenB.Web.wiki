When using data-binding for controls it is possible to automatically select the default control for a property. 

## Singular properties ##

Controls for singular properties are rendered based on the property type, defaults are shown below:

| Property Type | Resulting Control (Create Mode) | Resulting Control (Read Mode) |
| ------------- | ------------------------------- | ----------------------------- |
| Boolean       | Checkbox                        | Checkmark                     |
| String        | Textbox                         | Label                         |
| Integer       | Textbox                         | Label                         |
| Double        | Textbox                         | Label                         | 
| Date          | Calendar                        | Label                         |
| Time          | Timebox                         | Label                         |

It is possible to override the defaults. 

## Collections and lists ##
## Hierarchically constructed properties ##