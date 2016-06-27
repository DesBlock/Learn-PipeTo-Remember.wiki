### Class Types

***TODO***

#### Type class creation
```python
class Myclass(object):
    def __init__(self):
        self.x = 5
def printHam(self):
    print "ham"
TypleClass = type("TypeClass",(object,),
                 {"x":5,
                  "pHam":printHam})
#type(Name stored in mem, class inherited from(must be a tuple), functions and variables)

m = MyClass()
t = TypeClass()

print t.x,m.x
print t.pHam
#Returns 5,5
#Returns ham
```

Great for dynamically creating classes and using functions
What python does in the background

### Metaclasses

```python
#inherit from class that allows for creation of classes (type)
class Singleton(type): 
    #Store all instances of all classes created
    _instances = {} 
    #Overriding __call__ if called with these parameters (cls, *args, **kwargs)
    def __call__(cls, *args, **kwargs):
         if cls not in cls._instances:
             cls._instances[cls] = super(Singleton,cls)__call__(*args, **kwargs)
             #use python3 super if ==python3
             cls.x = 5
        return cls._instances[cls]

class MyClass(object):
    __metaclass__=Singleton #when class is defined looks for a metaclass definition

m = MyClass()
v = MyClass()
print m.x
m.x = 9
print v.x
#Returns 5,9
```
