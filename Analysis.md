# Major requirements:

๏ Locates and processes zero or more PDF files to be renamed in a particular directory

๏ Locates and extracts relevant data from a myElearning csv file

๏ Renames one or more PDF files according to convention (2) on project specification.

๏ Produces a list of missing submission files based on csv student list

๏ Original and renamed files are matched with a student correctly

๏ Test suite for evaluation of system performance

๏ Code storage on a GitHub repository


# Use cases: 

## High Level Use case:

Use Case: Formatting Assignment files

Actors: User

Type: Primary

Description: Use case begins once the user takes a CSV file and a collection of assignments files and place into a particular folder. The files are then 
located and extracted for the relevant data. The assignment files are then renamed according to the convention of the CSV file and a list of missing 
submissions is produced based on the CSV file student list. The renamed files are then placed into a nested folder. 


## Expanded Use Case: 

Use Case: Formatting Assignment files

Actors: User

Purpose: To capture the formatting of assignment files to be uploaded to myEleaning.

Type: Primary

Overview: Use case begins once the user takes a CSV file and a collection of assignments files and place into a particular folder. The files are then 
located and extracted for the relevant data. The assignment files are then renamed according to the convention of the CSV file and a list of missing 
submissions is produced based on the CSV file student list. The renamed files are then placed into a nested folder. 



    Actor	                                                                                  System Response

     1.	Use case begins after the user places a CSV file and assignment file into a folder.	  2. Files are located and extracted for their data  
 
                                                                                                  3. The assignment files are then renamed according to the convention of the CSV file

                                                                                                  4. A list of missing submissions is produced based on the CSV file student list

                                                                                                  5. The renamed files are then placed into a nested folder. 


## High Level Use case:

Use Case: Manage a student whose file is missing. John Doe

Actors: User

Type: Secondary	

Description: The user adds collection of files to rename and csv file of student information to the filesToRename directory. The csv file contains 
information for John Doe but his file is missing from the collection of assignment files, therefore, his name is added to the list of missing files.

## Expanded Use Case: 
Use Case: Manage a student whose file is missing. John Doe

Actors: User

Type: Secondary	

Description: The user adds collection of files to rename and csv file of student information to the filesToRename directory. The csv file contains 
information for John Doe but his file is missing from the collection of assignment files, therefore, his name is added to the list of missing files.

Typical order of events

     Actor Actions	                                                                                 System response


    1. User puts csv file, and assignment file collection into the filesToRename directory.	         2. Search for file that corresponds to john doe 
                                                                                                            in the csv
                                                                                               
                                                                                                         3. Not found
                                                                             
                                                                                                         4. Add john’s name to the list of missing assignment files

•	Alternate course of action for 3
- the file is found 

•	Alternate course of action for 4
- the file is renamed according to the naming convention and copied into a new directory called renamedFiles.

# Target students:

•Student whose name is present in the CSV file, but their submission file is missing.

•Student whose name is present in the CSV file, but their submission file name already fits the naming convention.

•Student whose name is present in the CSV file, but their submission file has to be renamed.
