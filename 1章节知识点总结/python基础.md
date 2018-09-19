# python 基础 笔记

## 1. 基本类型 ：

- 自动推测，强类型,type 查看类型
- 按值管理，引用计数 ， del 手动删
- 整数 ：
  - 进制：0x11 0o11 ...
  - 初始：0L 0.0 ...
- string :`' ' , " " , """ 多行 """`
  - 支持占位符 百分号链接 `“%d” % var`
  - 转义字符 `\r \n ...`
  - `r'  '` 里面内容默认转义 `u' '` utf-8
- 空值 none 不是 0

## 2. list

- `l = [1,"aaa",'c',0.3]`  可以不同类型 ， `[ ... ]` 表示
- `empty_list = []` 空表
- `l[0] ... l[2]` 索引访问
- `l[-2] ... l[-1]` 倒数索引 `l[-1] == 0.3`
- `l[1] = 123` 修改
- 操作
  - `l.append($var)` 尾插入
  - `l.insert(index,$var)` 索引处插入，元素后移
  - `l.pop()` 尾弹出,并返回删除的元素
  - `l.pop(index)` 索引删除，同上

```python
a = [1,2,3]
b = [4,5,6]
c = a + b
d = a * 3
print (c,'\n',d)

## ans :
# [1, 2, 3, 4, 5, 6]
# [1, 2, 3, 1, 2, 3, 1, 2, 3]
```

## 3. tulpe

- `tl = (1,"aaa",'c',0.3)`  read-only ， `( ... )` 表示
- `tl[0] ... tl[2]` 支持访问
- `ntl = ([12,"3"],12)` 中 `ntl[0]` 是 list,可以修改，如 `ntl[0].append("345")` 等
- `tl = ()` 空
- `tl = (1,)` 单元素时 ，加 `，` 识别，否则认为是单个变量

```python
1. --------
a = (1,2,"7")
b = ("44",'4',44)
c = a + b
d = a * 3
print(c,'\n',d)

# ans:
# (1, 2, '7', '44', '4', 44)
# (1, 2, '7', 1, 2, '7', 1, 2, '7')

2. --------
a = ([1,2],5)
 # a[1] = 4 TypeError: 'tuple' object does not support item assignment
a[0].append(3)
print(a)

# ans :
# ([1, 2, 3], 5)
```

## 4. 程序控制

> ### 缩进控制代码块

```python
# for :
l = [1,2,3]
for i in l:
    print(i)

# ans:
# 1
# 2
# 3

# if elif else
if(a):
elif(b):
else:

# while ():

# break 和 continue
```

## 5. dict

```python
d = {               # key 不重复
    'k1' : 'v1',
    'k2' : 'v2',
    'k3' : 'v3'
}
if 'k1' in d:
    print(d['k1'])
    print(d.get('k1'))

# ans:
# v1
# v1

for i in d: # 返回 key
    print(i , d[i])

# ans:
#k1 v1
#k2 v2
#k3 v3

for i in d.items(): # 返回tulpe = (key,value)
    print(i)

for x,y in d.items():
    print(x,y)

# ans:
# ('k1', 'v1')
# ('k2', 'v2')
# ('k3', 'v3')
# k1 v1
# k2 v2
# k3 v3
```

## 6.set

- `s = ([1,2,3])` 集合，去重

```python
s = set([1,2,3,4])
s2 = set([3,4,5,6])  
print(s & s2)        #{3, 4}
print(s | s2)        #{1, 2, 3, 4, 5, 6}
print(s ^ s2)        #{1, 2, 5, 6}
print(s - s2)        #{1, 2}
print(s2 - s)        #{5, 6}
s.add(1)
s.add(23)
print(s)             #{1, 2, 3, 4, 23}
s.remove(2)
s.pop()
print(s)             #{3, 4, 23}
```