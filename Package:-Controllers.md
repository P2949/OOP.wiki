## Documentation on the controllers package ## 

### AdminController ### 
The class Admin Controller handles all the data given to it by the view and sends the data to models package. It loads all the data from the csv files at the start. Can create a course or student. Enroll a student in a course. Lets the admin view all courses or students. Lets the admin view the program as a student. Checks if a selected option is invalid. Loads data to the csv files. 
<br>
### DatabaseController
The class Database Controller is for controlling the csv files. It can save, load, read and write to the csv files. It can delete lines of the csv files. It checks for duplicates within the csv files and can overrite that data. It can search for data within the csv files. It checks if theres any data missing in the csv files. It checks if theres existing data within the csv files.
<br>
### DataLoader
The class Data Loader loads all data from the csv files in the order of rooms, lecturers, modules, programs, sessions, groups, studets. It matches the group data with its correct session.
<br>
### StudentController
The class Student Controller handles all the input from the view according to the input it receives, and fetches the data it needs from models and that data is given back to the view for a student to read it. It can display the timetable, the modules, the lectures, the tutorials and, the labratories. It also checks if the input given is valid.
<br>
### TimetableController  
The class Timetable Controller 
# TODO #