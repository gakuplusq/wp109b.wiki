### Output  
```
輸出字元console.log("文字");
輸出數字console.log(i,j,i+j,i*j);
特殊字元console.log('+','-','*');
```
# [JavaScript Strings](https://www.w3schools.com/js/js_strings.asp)
## Rule
### count rule
```
未加" "視為數字
x=1+2 -->x=3  
x="1+2" -->x=1+2  
x="1"+"2" -->x="12"
```
### transform  
```
轉成大寫a.toUpperCase()
轉成小寫a.toLowerCase()
去掉前後空白y.trim()
連接字串x.concat(y)
```
# [JavaScript Arrays](https://www.w3schools.com/js/js_arrays.asp)
## [Create](https://www.w3schools.com/js/tryit.asp?filename=tryjs_array)
Example
```html
const cars = ["Saab", "Volvo", "BMW"];
```
## Tools
### 取出陣列  
for(var o of a) {  
(var o of a)是指o的值等於a的值  
### 多一個空格   
console.log("o=",o); }  
### 取消空格  
console.log("o=%s",o); }  
### 輸入
a.push( '\t'+(i*j) )  
### 輸出
console.log(a.join(' ')  
### 加入符號  
a.join('(特殊符號)')  
### 從最尾端移出陣列  
a.pop()  
### 最前端移出  
a.shift()  
### 順序調換
a.reverse()  
### 取出第二個到第四個之前
a.slice(2,4) [4,3]  
### 陣列排序小到大
a.sort()  