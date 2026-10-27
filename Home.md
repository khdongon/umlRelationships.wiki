#association 
class Teacher:
    def teach(self):
        print("The teacher is teaching.")

class Student:
    def learn(self, teacher):
        teacher.teach()
        print("The student is learning.")

teacher = Teacher()
student = Student()

student.learn(teacher)

#Dependency
class Printer:
    def print_document(self):
        print("Printing document...")

class Student:
    def submit_assignment(self, printer):
        printer.print_document()

printer = Printer()
student = Student()

student.submit_assignment(printer)

#Aggregation 
class Student:
    def __init__(self, name):
        self.name = name

class Classroom:
    def __init__(self, students):
        self.students = students

students = [Student("Anna"), Student("Ben")]
classroom = Classroom(students)

for student in classroom.students:
    print(student.name)
    
#Composition 
class Room:
    def __init__(self, name):
        self.name = name

class House:
    def __init__(self):
        self.room = Room("Bedroom")

house = House()

print(house.room.name)