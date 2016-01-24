# Mock-Up

## Command Line Tool

When the program is run, it asks the user to input the Start stop (From), Destination stop (To) and the time.
All of the inserted data will be in String format for the program to work with.
After the data is inserted, the program will print out the confirmation, that the stops are found and will start to look
for possible lines to get to the destination.
Finally, the best suited line will be shown on the screen, with the times of departure and arrival. Also the middle stops will be shown as well, to get a better understanding of the trip and where to change lines if needed.

## GUI

There is also a GUI mock-up to have some idea, how the system would look like.

![GUI](https://tripplannergui.mybalsamiq.com/mockups/4062327.png?key=3c368eee2b938a525d6f5044963c04019df77249)

On the left screen is the opening screen of the program. There are three text fields, that the user needs to fill out.
Under the text fields are two buttons, one to confirm the stops and time which pressed will start the trip planning, and a button to clear the text written on the fields.

On the right screen is a possible output with the Start as stop "Kosmos" and the destination as "Risti", time "8:30".
After pressing the search button, a table with all the information will be shown. The table contains Line number and name, departure times, the current stop and arrival times. First row has the start stop and the last one has the destination stop. All the middle stops are shown even if the line does not change.