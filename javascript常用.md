# 大全
https://developer.mozilla.org/en-US/docs/Web/API/Location

https://chentsu.wordpress.com/2014/01/03/javascript：回上一頁、各種跳轉頁面方法與-window-location-物件/

# 字串切割後存在array
var string = '1234567';<br>
var NewArray = new Array();<br>
var NewArray = string.split("4");<br>
document.write("切割出來的第一個區塊是 " + NewArray[0] + '');<br>
document.write("切割出來的第二個區塊是 " + NewArray[1]);<br>
# 字串取出末字
var str = '12345678';<br>
str = str.substring(str.length-1, str.length);  //8<br>
