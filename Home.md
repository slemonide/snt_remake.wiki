Welcome to the snt_remake wiki!

Common bugs:

```
function XYMap:safeAdd(x, y, data)
    if (not XYMap:contains(x, y)) then
        XYMap:add(x, y, data)
    end
end
```

should be

```
function XYMap:safeAdd(x, y, data)
    if (not self:contains(x, y)) then
        self:add(x, y, data)
    end
end
```

I.e. use `self` instead of class name