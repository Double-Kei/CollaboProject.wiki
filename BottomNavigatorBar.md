### Property
1. BottomNavigatorBar should be created as **StatefulWidget** because the screen needs to be rebuilt every time the category item created at the bottom is clicked. 
2. When a category is clicked on the page, the onTap method is executed with the category index as a parameter and the category screen is changed.


### Spec
- (required) items < List > : Category Item List
- (option) type : Acts when clicking on a category item (fixed / shifting)
- (option) selectedItemColor : The color that changes when you tap the category list
- (option) selectedLabelStyle : Set Category Item Text
- (option) unselectedItemColor : color for category list (default : gray)
- (option) currentIndex : Category Item index
- (option) onTap : A function that is executed when the category list is pressed, usually changes the index variable in currentIndex.

### TroubleShooting
- 


### Reference
- [Flutter Document - BottomNavigatorBar](https://api.flutter.dev/flutter/material/BottomNavigationBar-class.html)

