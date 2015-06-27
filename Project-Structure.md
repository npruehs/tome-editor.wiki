# Tome Files

Common Tome projects consist of several files, each of which can be checked in to version control for easy collaboration.

* **Project File (.tproj).** Contains base data about the project such as its name and a short description. Also holds references to all files of the other types mentioned below.
* **Field Definition Files (.tfields).** Specify names and types, textual descriptions, default values and constraints for all available data fields of the game.
* **Data Files (.tdata).** Hold the main game data, collections of records with field values.
* **Export Template Files (.texport).** Specify how to export game data so it can be read by the game engine.

# Creating A Project

Creating a new Tome project is pretty straight-forward:

1. Click _File > New Project..._
1. Specify a project name and location to create the project files at.
1. Click _OK_.

When creating a new Tome project, the above files will be created automatically in the specified directory.