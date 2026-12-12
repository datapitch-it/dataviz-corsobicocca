# Module 5 · Cleaning in Google Sheets: the tasks of the course materials

The course materials show five common cleaning tasks in Google Sheets, each with a short video. They use Google Sheets for convenience, because the spreadsheet can be shared online; other spreadsheet software has similar functions, but their names and precise functioning might differ.

## The shared spreadsheet

- **Data Visualization 2026-27 - Data Cleaning** (Google Sheets, view only): https://docs.google.com/spreadsheets/d/1pGHdYIjDmkyPg_is1LatIjtoqnCNU9pvyMXy4NweDKY/edit#gid=0
  The spreadsheet used in the videos. The course materials suggest making a copy on your own Google Drive, to look at the formulas and test them. For the add-ons and the script to work, you need to install them first.

## The basics

- Functions are written in the cell where you want the output, in the format `=FUNCTION_NAME(argument1, argument2, …)`. To apply a function to the rest of the column, drag it down from the corner of the cell, or double-click the corner.
- Google help: **Automatically create a series or list**: https://support.google.com/docs/answer/75509

## The five tasks

| Task | Functions or tools | Video | Google help |
|---|---|---|---|
| 1. Merge two sheets on the basis of a common column | FILTER | <a href="https://www.youtube.com/watch?v=A_CTABWV7g0" class="nomediaplugin">Data Cleaning - Merging two sheets on the basis of common column</a>, by Alice Corona | [FILTER](https://support.google.com/docs/answer/3093197) |
| 2. Extract a value from a cell into another column | SPLIT, INDEX, COUNTA | <a href="https://youtu.be/K0y1SaxmFbc" class="nomediaplugin">Data Cleaning - Extract value from a cell into another column</a>, by Alice Corona | [SPLIT](https://support.google.com/docs/answer/3094136), [INDEX](https://support.google.com/docs/answer/3098242), [COUNTA](https://support.google.com/docs/answer/3093991) |
| 3. Find and replace strings and characters | Find and replace; SUBSTITUTE, REPLACE, TRIM; IF, IFS | not available | [Find and replace](https://support.google.com/docs/answer/62754), [SUBSTITUTE](https://support.google.com/docs/answer/3094215), [REPLACE](https://support.google.com/docs/answer/3098247), [TRIM](https://support.google.com/docs/answer/3094140), [IF](https://support.google.com/docs/answer/3093364), [IFS](https://support.google.com/docs/answer/7014145) |
| 4. Geocode addresses | a custom script based on the Google Maps API | <a href="https://youtu.be/Yr0QEV1WNJI" class="nomediaplugin">Data Cleaning - Geocode locations</a>, by Alice Corona | [Geocoding With Google Sheets](http://willgeary.github.io/data/2016/11/04/Geocoding-with-Google-Sheets.html), by Will Geary |
| 5. Remove duplicates | an add-on; only after disambiguation and spelling checks (pill M5.05) | not available | [Remove duplicates](https://support.google.com/docs/answer/6325535) |

Note on task 4: the course materials warn that the service can geocode only a certain number of rows per day, and that other options exist, for example because of the terms of use of Google Maps.
