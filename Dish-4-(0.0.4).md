# Dish 0.0.4

Requirements:
1. Dish description should be displayed below dish name
2. Photo of a dish should be displayed to the left from the dish.
3. Search of a dish should be performed by context.
For example, we have two dishes with names 'test', 'best' if a search request 'e' as a result dishes with names 'test', 'best' should be visible.
4. List with all dishes should be visible by clicking 'Close search' button. (We reset search filter)

![default](https://user-images.githubusercontent.com/25455982/49341992-e6da5c00-f665-11e8-9e1a-e440c092feed.png) ![default](https://user-images.githubusercontent.com/25455982/49341989-d9bd6d00-f665-11e8-94e1-fcd4290b0802.png)

- Dish name is cut off, if it exceeds one line, the description of a dish is cut off if it is over two lines
![default](https://user-images.githubusercontent.com/25455982/52905547-cffedb00-324c-11e9-8ca5-1f107ca75adc.png)

Link to design:
https://marvelapp.com/aaiee8h/screen/51117196/handoff

## Navigation

| Selected Element| Navigate to| Pass data to next screen|
| :-----------| :-------: | :--------|
| Android back - button| Dish 1| None |
| Add dish '+' - button| Dish 2  | Navigation property |
| Back - arrow| Dish 1 |  None |
| Selected dish - item| Dish 6 |  Dish data, Ingredient data|
| Search - button| Dish 4 with search field in tabbar |  None|
| Close search - button| Dish 4 without search field in tabbar |  None|