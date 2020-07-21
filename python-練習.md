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