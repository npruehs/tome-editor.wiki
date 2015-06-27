Usually, in game development, providing and updating the game data is up to the game system designers and balancing designers. No matter which game you're working on, whether it's a role-playing game, a strategy game, a MOBA or a clone of Clash of Clans - it's these guys who spend weeks and months in huge spreadsheets, tweaking each and every single value of your game. The engineers in turn need to import all of this data into the game engine.

This data-driven approach facilitates quick iteration, ultimately resulting in a better game.

Obviously, the goal of each team should be to reduce the turnaround time to a minimum. This is usually achieved by creating a tool pipeline that automatically imports all data from the spreadsheets, sometimes using CSV as intermediate format. Other teams prefer to build their own editors from scratch.

Tome provides you all benefits of this approach, such as a nice editing environment for designers along with automatic data conversion for engineers, while eliminating many of their drawbacks by providing additional data validation, for instance.

## Data Format

Tome prefers text files over binary files, for many reasons. First, text files improve collaboration and work well with source control management, because they can be easily split and merged by anyone. Next, if something's messed up, it is usually possible to fix the data without the help of additional tools. Finally, compared to Excel spreadsheets for instance, text is usually platform-independent - you can use them on any platform and easily serialize them and send them over the network.

