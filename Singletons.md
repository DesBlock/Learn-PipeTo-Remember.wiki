Singletons are a data structure used so that a class only has one instance despite being called more than once

(ie.called one and value = 10, add 10 to value, called again, value =20 despite being called a second time)

```python
def singleton(myClass):
    instances = {}
    def getInstance(*args, **kwargs):
        if myClass not in instances:
            instances[myClass] = myClass(*args, **kwargs)
        return instances[myClass]
    return getInstance

@singleton
class TestClass(object)
    pass
x = TestClass()
```