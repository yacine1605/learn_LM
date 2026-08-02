this the checkpoint
Logical Model

To build this model, consider the following details:
•	Each employee is characterized by their number (Num_E), name, position, salary, and the department they are assigned to. An employee can only work in one department.
•	A department is identified by a number (Num_S) and is characterized by its label, and the name of its manager. A department can have multiple employees.
•	A project is identified by a project number (Num_P) and is characterized by its title, start date, end date, and the department to which it is assigned. A project is specific to one department, and a department can have multiple projects.
 Additionally, the role of each employee in a project must be tracked.

Departement(Num_S,label,manger_name)

Employer(Num_E , salary, name, position ,#Num_S )

Project(Num_P,title,startDate,EndDate ,#Num_S)

Participation(#Num_E , #Num_P,role)

