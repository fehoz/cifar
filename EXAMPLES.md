# cifar examples

Worked examples for cifar: each one shows a small input with a key lint problem and the exact report it produces.

## Example 1

```
$ cifar sample1.txt
cifar: document 1: fix (key lint)
```

Exit status: 1.

## Example 2

```
$ cifar sample2.txt
cifar: document 2: ok (key lint)
```

Exit status: 0.

## Example 3

```
$ cifar sample3.txt
cifar: document 3: warn (key lint)
```

Exit status: 1.

