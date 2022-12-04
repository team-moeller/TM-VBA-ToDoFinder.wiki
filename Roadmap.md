# Objectives of this document
This document is intended to provide an overview of the further development. It's not about listing every single little feature. It's much more about conveying the big picture of the next steps.

### ✔Level 0: Complete the proof of concept
The first step is to prove that the principle works. This means we can create an add-in for the VBA editor. We should have an entry in the add-ins menu and the form for the add-in should behave like a build in tool window.

This eliminates the main risks, and nothing stands in the way of further development.

## Level 1: Simple functionality
It should be possible to scan the VBA code for the keyword "TODO:" and show all findings in a list view. A double click on a listview entry should set the cursor in the corresponding line of code.

# Level 2: Additional functionality
We should have a STOP button to stop the search for further to-dos and a progress bar to visualize the process.

# Level next: Further enhancements
We will add some features to make the tool more helpful e.g. customize the ToDo keyword, different kinds of todos and so on.