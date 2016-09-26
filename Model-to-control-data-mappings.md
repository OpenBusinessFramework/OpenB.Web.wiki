## Single value properties 
Single values can be mapped to controls.
## Enumerable value properties
Enumerable values can be mapped to lists. Automated viewmodel generation will detect all properties which implement an enumerator and convert them to lists.
## Hierarchical value properties
Hierarchical value properties can be mapped to trees. 

#Automated binding
Each control supports automated binding. Automated binding can be done on _model level_ and on _property level_. 

## Automated model binding
When automated model binding is enabled, the following binding stack will be used:
* When the model has a property called 'Name', this property will be bound.
* When the model has properties with the exact same name as the control, these properties will be bound.
* When the control definition has custom binding definitions these will be used.