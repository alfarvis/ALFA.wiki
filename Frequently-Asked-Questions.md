## Frequently Asked Questions

__What if a command fails to execute?__

If a command failed to execute, Alfa waits for you to correct any errors that Alfa encountered. For example, you asked to load a file but the file is corrupted, Alfa will say "Failed to load file". In such a scenario, you can retry the command with a different set of inputs.
***
__What to do if user input is ambiguous?__

Alfa resolves ambiguous queries by asking for user input to resolve the ambiguity. For example, if you input

    load Madrid data

Alfa would respond back as

    Multiple files found:
        tumor data
        crime data
        vins test calibration data
        madrid air quality 2001
        madrid air quality 2002
        madrid air quality 2003
        madrid air quality 2004
        madrid air quality 2005
        madrid air quality 2006
        madrid air quality 2007

The user can then resolve the ambiguity by responding back as

      I want you to load Madrid air quality 2001 data

And then Alfa will load the correct data.
***
__What if Alfa fails to resolve the user input?__

In these cases, Alfa provides unique names for each object, command, and file that it knows about. The user can then refer to files and commands by their names and Alfa will immediately recognize them. These names are auto-generated but are human readable. For example, the name for load command is _load.import_. You can get a list of commands and their names by calling

    list commands

Similarly, you can get a list of available data files by asking Alfa to list files

    list files

If you want to load madrid air quality from 2004 without any ambiguity, you can call

    load.import  madrid.air.quality.2004

The results saved by Alfa are also saved using unique names. You can list available csv files loaded in history by calling

    list available csv files in history
***
### Adding a custom data file into Alfa
There are two ways to add a custom data file so that Alfa can find it. The first method is to edit _Alfarvis/resources/file_database.csv_ to add the path to the file and specify the keywords associated with the file. This process is tedious but allows the user to add custom keywords describing the file.

The other approach is for Alfa to figure out the file given the folder it lives in. You can add a few common data folders to the file database, and Alfa will figure out the file keywords based on its name and type. Alfa creates a database every time it loads up so any changes to folders will be visible after boot up.

For example, if you have an abc_data.csv in the downloads folder, you can load the csv file using any of the following instructions

      load abc data from downloads
      load abc data

The second command can lead to ambiguity if there are multiple abc data files in other folders specified by the user.