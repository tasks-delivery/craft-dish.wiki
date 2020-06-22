# Ingredient 0.0.1

Requirements:
1. Ingredient weight should be displayed below ingredient name
2. It is possible to select several ingredients in a list
3. Search of a ingredient should be performed by context. For example, we have two ingredients with names 'test', 'best' if a search request 'e' as a result ingredients with names 'test', 'best' should be visible.
4. List with all ingredients should be visible by clicking 'Close search' button. (We reset search filter)

![default](https://user-images.githubusercontent.com/25455982/51084551-b0036580-173c-11e9-90c4-929fea93072a.png) ![default](https://user-images.githubusercontent.com/25455982/51084545-a5e16700-173c-11e9-8f01-7e84e3c0deff.png)

![default](https://user-images.githubusercontent.com/25455982/52737224-dbe46600-2fdc-11e9-996c-9aaa9d9808cb.png)


Link to design:
https://marvelapp.com/aaiee8h/screen/52328289/handoff

## Navigation

| Selected Element| Navigate to| Pass data to next screen|
| :-----------| :-------: | :--------|
| Android back - button| Dish 1| Navigation property|
| Add ingredient '+' - button| Ingredient 2  | Navigation property |
| Back - arrow| Dish 1 |  Navigation property|
| Search - button| Ingredient 1 with search field in tabbar |  Navigation property|