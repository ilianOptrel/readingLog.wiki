# Links & Resources
- [The Hitchhiker's Guide to Python](https://docs.python-guide.org/)

# IDEs
- [x] RealPython: [SublimeText](https://realpython.com/setting-up-sublime-text-3-for-full-stack-python-development/)
   - In today’s world of HTML5 and mobile development, JavaScript is literally everywhere. EVERYWHERE. Python coupled with a framework such as [Django](https://realpython.com/get-started-with-django-1/) or Flask is not enough.
   - [ ] [Some plugins](https://codingnomads.co/blog/learn-to-code/customizing-sublime-text-for-python/)
   - [ ] chek out linter
   - [ ] set up run on sublime text
- [ ] RealPython: [An Effective Python Environment: Making Yourself at Home](https://realpython.com/effective-python-environment/)
- [ ] RealPython: [Vim and Python](https://realpython.com/vim-and-python-a-match-made-in-heaven/)

# Pythonic Programming
- [x] Stackoverflow: [Pythonic](https://stackoverflow.com/questions/25011078/what-does-pythonic-mean)
   - `import this`
- [ ] Towards Data Science: [10 intermediate topics](https://towardsdatascience.com/10-topics-python-intermediate-programmer-should-know-3c865e8533d6)
- [x] Towards Data Science: [magic/dunder functions](https://towardsdatascience.com/how-to-write-awesome-python-classes-f2e1f05e51a9)

# Object-oriented
- [x] RealPython: [Providing Multiple Constructors in Your Python Classes](https://realpython.com/python-multiple-constructors/)
   - `@classmethod`
   - `@singledispatchmethod`
- [x] PyData: James Powell - [Objectionable content](https://www.youtube.com/watch?v=1SHi1kriJI4)
   - Classmethods: Alternatives to `isinstanceof`-checks in init («init overloading»)
```python
class Network:
    def __init__(self, *resistors):
        self.resistors = resistors

    @classmethod
    def from_file(cls, filename):
        with open(filename) as f:
            ...
        return cls(...)

net = Network.from_file('network.json')
```
   - Properties (don't do data validation in the init)
```python
class Resistor:
    def __init__(self, number, manufacturer, resistance=10):
        self.number, self.manufacturer, self.resistance = number, manufacturer, resistance

   @property
    def resistance(self)
        return self._resistance

    @resistance.setter
    def resistance(self, value)
        if value < 0: 
            raise ValueError('resistor must be positive')
        self._resistance = value

r = Resistor('xyz', 'taiyo', 10)
r.resistor = -10
```
- [ ] Raymond Hettinger:[Python's class development toolkit](https://www.youtube.com/watch?v=HTLu2DFOdTg)

# Testing
- [x] RealPython: [Testing](https://realpython.com/python-testing/)
- [ ] RealPython: [CLI Testing](https://realpython.com/python-cli-testing/)
- [ ] RealPython: [Doctest](https://realpython.com/python-doctest/)

# Continuous Integration
- [ ] RealPython: [CI](https://realpython.com/python-continuous-integration/)
- [ ] Github: [CI/DC](https://resources.github.com/ci-cd/)

# Python Tricks the Book by Dan Bader
- [ ] 2.1 Assertions
   - Internal self-checks declaring certain conditions as impossible in my code
   - unrecoverable errors, not expected errors that user can correct
   - should only be raised by bugs
   - debugging aid, not for run-time errors

# Python Documentation - Tutorial
- asdf

# PEP
- [ ] PEP257 [Docstring Conventions](https://peps.python.org/pep-0257/)