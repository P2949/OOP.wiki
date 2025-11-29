## Documentation of the models package ##

### CSVModel ###
The CSV model class is an interface thats forces the architecture to remain the same throught the programme.

### Module ###


### Session ### 
The Session class represents a session in the system, it is a parent class to Labrotory, Tutorial, and Lecture. It links to the classes of Module, Lecturer, and Room. Checks if a session ends after it starts. Checks if the session is between the universities open times. It initailizes the day of the week. It stores the module, the lecturer, the room, the day, the start time, the end time, the start week, and the end week.

### Labrotory ### 
The Labrotory class represents a labrotory session, it is a child class of Session. It links to the classes of the of Module, Lecturer, and room. It checks of the room is type is labrotory. It writes the session type, the module, the lecturer, the room, the day, the start week, the start time, the end time, and the end week to the csv files. It adds the appropiate headers to the csv files aswell.

### Tutorial ### 
The Tutorial class represents a tutorial session, it is a child class of Session. It writes the session type, the module, the lecturer, the room, the day, the start week, the start time, the end time, and the end week to the csv files. It adds the appropiate headers to the csv files aswell.

### Lecture ###
The Lecture class represents a lecture session, it is a child class of Session. It links to the classes of the of Module, Lecturer, and room. It writes the session type, the module, the lecturer, the room, the day, the start week, the start time, the end time, and the end week to the csv files. It adds the appropiate headers to the csv files aswell.