Add something extra to a function

***Takes:***
```python
def addOne(myFunc):
    def addOneInside():
        return myFunc() +1
    return addOneInside

def oldFunc():
    return 3

newFunc = addOne(oldFunc)
print oldFunc(),newFunc()
#Returns 3,4
```

***Translastes to:***
```python
def addOne(myFunc):
    def addOneInside():
        return myFunc() +1
    return addOneInside

@addOne
def oldFunc():
    return 3

print oldFunc()
#Returns 4
```