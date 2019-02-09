# Dish 0.0.7

![default](https://user-images.githubusercontent.com/25455982/51084251-927fcd00-1737-11e9-8145-f77b022b6dc2.png) ![default](https://user-images.githubusercontent.com/25455982/51084249-88f66500-1737-11e9-96c1-0542c293cc1c.png)

Validation hint if dish already exists. The same format of hint for message 'Dish name cannot be empty or contain only spaces'

![default](https://user-images.githubusercontent.com/25455982/50541962-22fbd080-0bc2-11e9-8868-c3c33d602dc5.png)

Link to design:
https://marvelapp.com/aaiee8h/screen/52327701/handoff

Requirements:
1. Dish description should have limit for input 120 symbols.
2. Dish name should have limit for input 30 symbols. 
3. Name cannot be empty, warning message 'Dish name cannot be empty or contain only spaces' should be visible
4. Description can be empty.

## Navigation

| Selected Element| Navigate to| Pass data to next screen|
| :-----------| :-------: | :--------|
| Android back - button| Dish 6 | Dish data not saved |
| Back - arrow| Dish 6 |  Dish data not saved |
| Make photo- button| Dish 5 | None |
| Delete - button| Dish warning 1 | None |
| Save - button| Dish 8 |  Dish data saved |