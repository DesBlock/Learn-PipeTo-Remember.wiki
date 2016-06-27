###Factories

A design pattern in which a function chooses what class to return/create

```python
BaseClass = type("BaseClass",(object,),{})
C1= type("C1",(BaseClass,),{"x":1})
C2= type("C2",(BaseClass,),{"x":30})

def MyFactory(myBool):
    return C1() if myBool else C2()

m= MyFactory(True)
v= MyFactory(False)
print m.x, v.x
#Returns 1,30 
```

###Class Method Decorator
Allow calling of a method without creating an instance of the Class
```python
class MyClass:
    @classmethod
    def printHam(self):
        print "hame"

MyClass.printHam()
#Returns Ham
```
```python
BaseClass = type("BaseClass",(object,),{})

@classmethod
def Check1(self,myStr):
    return myStr =="ham"

@classmethod
def Check2(self,myStr):
    return myStr =="sandwich"

C1= type("C1",(BaseClass,),{"x":1,"Check":Check1})
C2= type("C2",(BaseClass,),{"x":30,"Check":Check2})

def MyFactory(myStr):
    for cls in BaseClass.__subclasses__():
        if cls.Check(myStr):
            return cls()

m= MyFactory("ham")
v= MyFactory("sandwich")
print m.x, v.x
#Returns 1,30 
```