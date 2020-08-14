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

- リスト => タプル

```py
print(tuple([1, 3, 5]))
```

- タプル => リスト

```py
print(list((1, 2, 3)))
```
