```py
print("name: %s, score: %f" % (name, score))
print("name: %-10s, score: %.2f" % (name, score))
print("name: {0:10s}, score: {1:10.2f}".format(name, score))
print("name: {0:>10s}, score: {1:<10.2f}".format(name, score))
```

```py
print("Great!" if score > 80 else "so so ...")
#print("Great!" if score > 80) SyntaxError
#print("Great!" if score > 80 "Good!" elif score > 60 else "so so ...") SyntaxError
```

```py
i = 0

while i < 10:
    if i == 5:
        break
    print(i)
    i += 1
else:
    print("end")
```

```py
for i in range(10):
    if i == 5:
        continue
    print(i)
else:
    print("end")
```

```py
def say_hi(name, age = 20):
    retur

say_hi("tom", 23)
say_hi("bob", 21)
say_hi("steve")
say_hi(age = 18, name = "carol")
```

```py
def say_hi():
    return "hi"

msg = say_hi()
print(msg)
```

```py
def say_hi():
    pass

msg = say_hi()
print(msg)
```

```py
msg = "hello"

def say_hi():
    msg = "hi"
    print(msg)

say_hi()
print(msg)
```

```py
class User:
    count = 0
    def __init__(self, name):
        User.count += 1
        self.name = name

print(User.count)
tom = User("tom")
bob = User("bob")
print(User.count)
print(User.count)
print(tom.count)

print(tom.name)
print(bob.name)
```

```py
class User:
    count = 0
    def __init__(self, name):
        User.count += 1
        self.name = name
    def say_hi(self):
        print("hi {0}".format(self.name))
    @classmethod
    def show_info(cls):
        print("{0} instances".format(cls.count))

tom = User("tom")
bob = User("bob")
tom.say_hi()
bob.say_hi()

User.show_info()
```

```py
class User:
    def __init__(self, name):
        self.name = name
    def say_hi(self):
        print("hi {0}".format(self.name))

class AdminUser(User):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age
    def say_hello(self):
        print("hello {0} ({1})".format(self.name, self.age))
    def say_hi(self):
        print("[admin]hi {0}".format(self.name))

tom = AdminUser("tom", 23)
print(tom.name)
tom.say_hi()
tom.say_hello()
```

```py
class A:
    def say_a(self):
        print("A!")
    def say_hi(self):
        print("hi! form A!")

class B:
    def say_b(self):
        print("B!")
    def say_hi(self):
        print("hi! form B!")

class C(A, B):
    pass

c = C()
c.say_a()
c.say_b()
c.say_hi()
```

---

```py
# import mypackage.user
# import mypackage.user as mymodule
from mypackage.user import AdminUser

tom = AdminUser("tom", 23)
print(tom.name)
tom.say_hi()
tom.say_hello()
```

```py
# mypackage/user.py
class User:
    def __init__(self, name):
        self.name = name
    def say_hi(self):
        print("hi {0}".format(self.name))

class AdminUser(User):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age
    def say_hello(self):
        print("hello {0} ({1})".format(self.name, self.age))
    def say_hi(self):
        print("[admin]hi {0}".format(self.name))
```

```py
# mypackage/__init__.py
```

---

```py
class MyException(Exception):
    pass

def div(a, b):
    try:
        if (b < 0):
            raise MyException("not minus")
        print(a / b)
    except ZeroDivisionError:
        print("not by zero!")
    except MyException as e:
        print(e)
    else:
        print("no exeption!")
    finally:
        print("-- end --")

div(10, -2)
```

```py
#リスト型
scores = [40, 50]
print(scores[0])
scores[0] = 45
print(len(scores))
scores.append(100)
print(scores)

for score in scores:
    print(score)

for i, score in enumerate(scores):
    print("{0}: {1}".format(i, score))
```

```py
#タプル

items = (50, "apple", 32.5)
print(items[1])

print(list((1, 3, 5)))
print(tuple([1, 3, 5]))
```

```py
#タプル

scores = [40, 50, 70, 90, 60]
print(scores[1:4])
print(scores[:2])
print(scores[3:])
print(scores[-3:])

s = "hello"
print(s[1:4])
```

```py
#セット

# a = set([5, 4, 8, 5])
a = {5, 3, 8, 5}
print(a)
print(5 in a)
a.add(2)
a.remove(3)
print(a)
print(len(a))

a = {1, 3, 5, 8}
b = {3, 5, 8, 9}
print(a | b)
print(a & b)
print(a - b)
```

```py
#辞書型
sales = {"taguchi": 200, "fkoji": 400}
print(sales["taguchi"])
sales["taguchi"] = 300
sales["dotinstall"] = 500
del(sales["fkoji"])
print(sales)

for key, value in sales.items():
    print("{0}: {1}".format(key, value))
```

```py
#イテレータ
scores = [40, 50, 70, 90, 60]
it = iter(scores)
print(next(it))
print(next(it))
print("hello")
print(next(it))

def get_inifinite():
    i = 0
    while True:
        yield i * 2
        i += 1

g = get_inifinite()
print(next(g))
print(next(g))
print(next(g))
```



