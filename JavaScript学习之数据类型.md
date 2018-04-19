# JavaScript学习之数据类型

标签（空格分隔）： JavaWeb学习

---

## JS中的数据类型
### 原始类型
- JavaScript中有5种原始类型, 既Undefined, Null, Boolean, Number和String. 每一种原始类型都定义了自身的取值范围和表示形式, 仔JavaScript中提供了typeof运算符获得每一个变量的类型.

```javascript
    var iValue = 20;
    var sValue = "字符串";
    alert(typeof iValue);       // 输出number
    alert(typeof sValue);       // 输出string
```

- typeof运算符可以返回如下5个值中的一个
    1. undefined: 变量是Undefined类型.
    2. boolean: 变量是Boolean类型.
    3. number: 变量是Number类型.
    4. string: 变量是String类型.
    5. object: 变量是引用类型或者Null类型.
> 下面就分别介绍上面的5种返回值

- 1. Undefined类型只有一个值, 就是undefined, 如果要判断未使用关键字var定义的变量是否为undefined, 可以编写如下代码: 
```javascript
	alert(typeof abc);
	
	// typeof 返回的是字符串, 所以要用字符串"undefined"判断
	if (typeof abc == "undefined") {
		alert("abc未定义")
	}
```
如果变量是使用var来定义的也没有初始化, 那么这个变量的初始值就是undefined,
```javascript
    var name;
    // 直接判断
    if(name == undefined) {
        alert("name未初始化");
    }
    // 使用typeo法判断
    if(typeof name == "undefined") {
        alert("name未初始化");
    }
```