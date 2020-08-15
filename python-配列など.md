- リストとタプル
  - 順序付きのデータ型
- 集合型
  - 順序なしかつ、重複を許さない
- 辞書型
  - キーバリュー

---

- リスト

```py
enemy = ["a","b","c"]
print(enemy[0])
print(enemy[1])
print(enemy[2])
```

```py
scores = [40, 50]
print(scores[0])
scores[0] = 45
print(len(scores))
scores.append(100)
print(scores)
```

```py
for score in scores:
    print(score)

for i, score in enumerate(scores):
    print(f"{i} {score}")
```

- タプル

```py
ITEM = ("薬草", "鉄の鍵")
print(ITEM)
```

宣言時に代入した値を変更できない

---

- リスト・タプル

```py
scores = [40, 50, 70, 90, 60]

print(scores[1:4]) # [50, 70, 90]
print(scores[:2]) # [40, 50]
print(scores[3:]) # [90, 60]
print(scores[-3:]) # [70, 90, 60]

print("hello"[1:3]) # el
```

- リスト => タプル

```py
print(tuple([1, 3, 5]))
```

- タプル => リスト

```py
print(list((1, 2, 3)))
```

---

- 集合型

```py
a = set([5, 4, 8, 5])
b = {5, 3, 8, 5}

print(b)
print(5 in b)
b.add(2)
print(b)
b.remove(3)
print(b)
print(len(b))

c = {1, 3, 5, 8}
d = {3, 5, 8, 9}
print(c | d) #和集合
print(c & b) #積集合
print(c - d) #差集合
```

- 辞書型

```py
sales = {"taguchi": 200, "fkoji": 400}
print(sales["taguchi"])
sales["taguchi"] = 300
print(sales)
sales["dotinstall"] = 500
print(sales)
del(sales["fkoji"])
print(sales)

for key, value in sales.items():
    print(f"{key} {value}")
```

---

- イテレータ

```py
scores = [40, 50, 70, 90, 60]

it = iter(scores)
print(next(it))
print(next(it))
print(next(it))

for score in scores:
    print(score)

def get_infinite():
    i = 0
    while True:
        yield i * 2
        i += 1

g = get_infinite()
print(next(g))
print(next(g))
print(next(g))
print(next(g))
print(next(g))
```

---

```py
def triple(n):
    return n * 3

print(list(map(triple, [1, 2, 3])))

print(list(map(lambda n: n * 3, [1, 2, 3])))
```

```py
def is_even(n):
    return n % 2 == 0

print(list(filter(is_even, range(10))))

print(list(filter(lambda n: n % 2 == 0, range(10))))
```

---

- 内包表記

```py
print([i for i in range(10)])

print([i * 3 for i in range(10)])

print([i * 3 for i in range(10) if i % 2 == 0])

# ジェネレータ
print((i * 3 for i in range(10) if i % 2 == 0))
print(i * 3 for i in range(10) if i % 2 == 0)
# 集合型
print({i * 3 for i in range(10) if i % 2 == 0})
```

