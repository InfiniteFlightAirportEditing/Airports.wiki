<img src="http://3.bp.blogspot.com/-fKTKY3P8Ie0/U74Ufh1kIhI/AAAAAAAAAdI/TJyapM-vsSo/s1600/InfiniteFlightLogo450x180.png" />

#Recloning Repositories#

An issue not known by many is people committing their apt.dat files on top of each other and merging them with the original file instead of the changed file.

**Example**: Person A makes some changes to an airport and there are some bugs or things that could be improved. Now, Person B decides to edit that same airport again to fix the bugs, but Person B can't find them! Now Person B decides to make his own changes.

What happened here? Both Person A and Person B had the same repository version installed on their computer. Now Person A committed changes to a file, but Person B did not reclone the repository to his computer to update his files with Person A's changes.

##How To Reclone The /Airports Repository##

1. Visit the [/Airports](https://github.com/InfiniteFlightAirportEditing/Airports) repository
2. Click the "Clone in Desktop" button on the right side of the screen
3. Navigate to where your old repository is stored
4. Click "Save"
5. Click "Replace"

This will replace Person B's old repository with the new one, containing Person A's changes
