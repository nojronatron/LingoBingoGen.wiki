Welcome to the LingoBingoGen wiki!

The project has reached a point where it is usable in a Windows Console.

# Platform
Windows x86/x64 (AnyCPU)

# Components
* Console UI - Good ole Console project with a most excellent ascii menuing system.
* FileManagementHelper - Helper functions to manage XML and File.IO operations.
* LingoBingoGenerator - Core code that generates a list of Lingo Words that can be consumed by a UI for display.
* SolutionUnitTests - Contains unittests for FileManagementHelper and LingoBingoGenerator.
* WindowsFormsUI - Not implemented (sleeping)

# References and Dependencies
* Mostly internal references to DotNet 7.2.x and the *Helper dlls
* MSTest.TestFramework v.2.1.0 in SolutionUnitTests project
* MSTest.TestAdapter v2.1.0 in SolutionUnitTests project

# How to build
## Requirements
* Visual Studio 2019 (v.16.4.2 or newer)
* Clone tag="FirstRelease"
* Build: ConsoleUI => Release, Any CPU

## Output
* ConsoleUI.exe (bug: rename appropriately)
* FileManagementHelper.dll
* LingoBingoGenerator.dll
* "FileManagementHelper\StaticDefaultWords.xml"

## Post-build
* Rename StaticDefaultWords.xml to LingoWords.xml and put it in the same folder as the executable and DLL's
Note: I have written a powershell script to perform the move & rename steps for me, you can do the same. Just make sure the dll's are in Path and LingoWords.xml (the default collection of words) is in same folder as the exe.

# XML Schema
Very simple, easy to work with, single-rooted elements.

## Example
`<?xml version="1.0" encoding="utf-8" ?>`

`<Words>`

`  <Item>`

`    <Category>CSharp</Category>`

`    <Word>method</Word>`

`  </Item>`

`</Words>`


## Notes on XML format and editing
* You can feel free to edit the LingoWords.xml file. Note the requirements below. If you bungle the XML that's okay just copy  from the defaultLingoWords.xml file.
* The root element is Words. There should be only one.
* When a new Category is added, it is appended to root Words as a descendant element, and a new Word element **must** be added as well.
* When a new Word is added is **must** be after the a Category element.
* Category and Word elements are always descendants of an Item element.
* Editing by hand is okay (of course) but the code should always produce a valid document that follows these rules.

# How To Use
This is a fairly simple program. It is meant for generating bingo boards in a very simplistic way. Playing a round of "Bingo" is not yet possible.

Run the exe and a menu system will appear:

`Choose from the following options:`

        `1. Generate a board using default words.`
        `2. Generate a board using words in existing category.`
        `3. Add words to an existing category.`
        `4. Add a new category of words.`
        `9. Load a custom category and word list (LingoWords.xml).`
        `Q. Quit.`

`Your choice:`

Make a selection using the keyboard numberpad or the letter 'q' (case-insensitive).

## Menu Item Descriptions
* 1. Generate a board using default words: Produce a simple Lingo Bingo board filled with alpha-phonetics.
* 2. Generate a board using words in existing category: You will be shown a list of existing categories. Type-in the name of an existing category and a Lingo Bingo board filled with randomly selected words from the LingoWords.xml file. 
* 3. Add words to an existing category: You will be shown a list of existing categories. Type the name of an existing category and you will then be prompted to add word(s) to that category. Use 'q' to quit entering new words. The next time you select Menu item 2, a randomizer will select from your words and the existing ones in that category to produce a bingo board.
* 4. Add a new category of words: You will be prompted to create a unique category name, then you will be prompted for just the first word to add to that category, then returned to the menu. If you try Menu Item 2 and select your newly created category, the app will tell you there aren't enough words in that category to create a bingo board. You will need to use Menu Item 3 to add words to the category until there are at least 24 (more is okay).
* 9. Load a custom category and word list: This will load whatever (valid) xml definition of category/ies and words in LingoWords.xml in the exe's path. Every time you add categories and words using Menu items 3 and 4, this file is updated, and a .bak file of the previous version of LingoWords is created.
* Q. Quit. Exit the program.

Hopefully all of these items are fairly clear and obvious.

# Features
A private list of future features exists, but is on the back-burner for now due to other commitments.

# Bugs
**There are bugs**. As they are squashed I'll commit to the repo.
You can feel free to submit bugs via this repo's ISSUES.

# Feedback
Please use this repo's ISSUES list and prefix the item with the word "Feedback". Be kind.