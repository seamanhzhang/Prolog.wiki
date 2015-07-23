## 练习题 1.1

下面的字符序列哪些是原子，哪些是变量，哪些两者都不是？

1. vINCENT
2. Footmassage
3. variable23
4. Variable2000
5. big_kahuna_burger
6. 'big kahuna burger'
7. big kahuna burger
8. 'Jules'
9. _Jules
10. '_Jules'

### 我的答案：

vINCENT，variable23，big_kahuna_burger，'big kahuna burger'，'Jules'，'_Jules'是原子；

Footmassage，Variable2000是变量；

big kahuna burger两者都不是

---

## 练习题 1.2

下面的字符序列中哪些是原子，哪些是变量，哪些是复杂语句，哪些什么都不是？给出每个复杂语句的函子和元数。

1. loves(Vincent, mia)
2. 'loves(Vincent, mia)'
3. Butch(boxer)
4. boxer(Butch)
5. and(big(burger), kahuna(burger))
6. and(big(X), kahuna(X))
7. _and(big(X), kahuna(X))
8. (Butch kills Vincent)
9. kills(Butch Vincent)
10. kills(Butch, Vincent

### 我的答案：

'loves(Vincent, mia)'是原子；

没有变量；

复杂语句有：

loves(Vincent, mia)，函子是loves，元数是2；

boxer(Butch)，函子是boxer，元数是1；

and(big(burger), kahuna(burger))，函子是and，元数是2；

and(big(X), kahuna(X))，函子是and，元数是2；

什么都不是的包括：Butch(boxer)，_and(big(X), kahuna(X))，(Butch kills Vincent)，kills(Butch Vincent)，kills(Butch, Vincent。