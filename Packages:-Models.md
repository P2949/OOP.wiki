## Documentation of the models package ##

### CSVModel ###
The CSV model class is an interface thats forces the architecture to remain the same throught the programme.

### Person ###
The Person class instantiates a new person. It declares a persons name and age.

### Staff ###
The Staff class instantiates a new staff member, it is a child class of Person. It declares a staff ID and a department. 

### Lecturer ###
The Lecturer class instantiates a new lecturer, it is a child class of Staff. Links to class Module. It manages the lecturers list of modules taught by being able to add, remove and change modules. It converts the modules taught list, the staff ID, the name, the age, the department and module codes into csv format. It gets the csv headers.

### Student ###
The Student class instantiates a new student, it is a child class to Person. Links to classes Program and Group. Declares the student ID, the program, and the year of study. Adds one to the student counter. Sets the program that the student has. Can add and remove students from groups. Can clear a group. It converts group ID, session, class, module code, day, start time, and room into csv format. It converts Student ID, name, age, program, year of study, and group ID to csv format in a deiffernt array. 

### Group ###
The Group class instantiates a new group. Links to classes Session, Room and Student. Declares a group ID, a session, and array list of students. Sets an array list of enrolled students. Can add or remove students from a group. It converts module, day, start time, room number, and group ID to csv format. 

### Program ###
The Program class represents a program in the system. Links to class Module. Declares the program name and total modules in the program. Sets a list of modules that are taught. Can add a module to the program. It converts the program name, the total modules, and the module codes to csv format.

### Module ###
The Module class creates a module in the system. It links to the classes of Lecturer and Group. Declares the module code, the module name, the lecturer, the lenght in weeks, and the start week. Can add or remove the module to a lecturers list of taught modules. Can add or remove students from a list of enrolled students in the module. It can manage sessions and groups by adding, removing and changing them. It converts all its data into csv format and gets the csv headers.

### Room ###
The Room class represents a room. Links to class Group. Declares a room number, room capacity, type, whether its occupied or not, and building. Has enums of room types Classroom and Labrotory. Can add and remove sessions from a room. It converts the room number, room capacity, room type, building and if its occupied to csv format.

### Session ### 
The Session class represents a session in the system, it is a parent class to Labrotory, Tutorial, Room, and Lecture. It links to the classes of Module, Lecturer, and Room. Checks if a session ends after it starts. Checks if the session is between the universities open times. Has enums of the days of the week. Declares the module, the lecturer, the room, the day, the start time, the end time, the start week, and the end week.

### Labrotory ### 
The Labrotory class represents a labrotory session, it is a child class of Session. It links to the classes of the of Module, Lecturer, and room. It checks of the room is type is labrotory. It converts the session type, the module, the lecturer, the room, the day, the start week, the start time, the end time, and the end week into the csv format. It gets the csv header.

### Tutorial ### 
The Tutorial class represents a tutorial session, it is a child class of Session. It converts the session type, the module, the lecturer, the room, the day, the start week, the start time, the end time, and the end week into the csv format. It gets the csv header.

### Lecture ###
The Lecture class represents a lecture session, it is a child class of Session. It links to the classes of the of Module, Lecturer, and room. It converts the session type, the module, the lecturer, the room, the day, the start week, the start time, the end time, and the end week to the csv files. It gets the csv header.