# Dish 0.0.2

![default](https://user-images.githubusercontent.com/25455982/49670369-90aa5600-fa75-11e8-8f1f-cc5028ffceab.png) ![default](https://user-images.githubusercontent.com/25455982/49670359-8720ee00-fa75-11e8-843c-b29862d9cf70.png)

Link to design:
https://marvelapp.com/aaiee8h/screen/51115162/handoff

Requirements:
1. Dish description should have limit for input 120 symbols.
2. Dish name should have limit for input 30 symbols. 
3. Dish Name cannot be empty, warning message 'Dish name cannot be empty or contain only spaces' should be visible
4. Description can be empty.

## Navigation

| Selected Element| Navigate to| Pass data to next screen|
| :-----------| :-------: | :--------|
| Android back - button| Dish 4 | None |
| Save - button| Dish 3  (if dish name is unique) | Dish name and dish descr |
| Save - button| Hint with error text (if dish name already exists) | Dish name and dish descr |
| BackArrow - button| Dish 4 |  None |

Additional description:
For dish name field was added char calc element, please have a look below.

![default](https://user-images.githubusercontent.com/25455982/50542094-23e23180-0bc5-11e9-8c64-7b599cbe2443.png)

