###Build a Wikipedia Viewer|维基百科检索条
#### Objective|目标
Build a web page that could get random quotes from a database. Here are some examples:[FCC:Random Quote Machine](https://codepen.io/FreeCodeCamp/full/ONjoLe/)
#### User story|要做到的功能
- [x]  I can search Wikipedia entries in a search box and see the resulting Wikipedia entries. 
- [x]  I can click a button to see a random Wikipedia entry.

#### Notes|思路
html | javascript  | css
------------ | ------------- | ------------
```<h1>title</h1>```| ```function getQuote(){}``` | 1.position
```<div class="quoteContainer"></div>``` | ```var quotes=[{},{}...]``` | 2.backgroun-color changing and animation
```<button class="but" onclick="getQuote()"></button>``` |  | 3.
ps:
1.可以用外部API引用名言，也可以自己创建一个名言库。
#### Review|温故
* [Use HTML5 to Require a Field](https://www.freecodecamp.com/challenges/use-html5-to-require-a-field#?solution=%0A%3Clink%20href%3D%22https%3A%2F%2Ffonts.googleapis.com%2Fcss%3Ffamily%3DLobster%22%20rel%3D%22stylesheet%22%20type%3D%22text%2Fcss%22%3E%0A%3Cstyle%3E%0A%20%20.red-text%20%7B%0A%20%20%20%20color%3A%20red%3B%0A%20%20%7D%0A%0A%20%20h2%20%7B%0A%20%20%20%20font-family%3A%20Lobster%2C%20Monospace%3B%0A%20%20%7D%0A%0A%20%20p%20%7B%0A%20%20%20%20font-size%3A%2016px%3B%0A%20%20%20%20font-family%3A%20Monospace%3B%0A%20%20%7D%0A%0A%20%20.thick-green-border%20%7B%0A%20%20%20%20border-color%3A%20green%3B%0A%20%20%20%20border-width%3A%2010px%3B%0A%20%20%20%20border-style%3A%20solid%3B%0A%20%20%20%20border-radius%3A%2050%25%3B%0A%20%20%7D%0A%0A%20%20.smaller-image%20%7B%0A%20%20%20%20width%3A%20100px%3B%0A%20%20%7D%0A%3C%2Fstyle%3E%0A%0A%3Ch2%20class%3D%22red-text%22%3ECatPhotoApp%3C%2Fh2%3E%0A%0A%3Cp%3EClick%20here%20for%20%3Ca%20href%3D%22%23%22%3Ecat%20photos%3C%2Fa%3E.%3C%2Fp%3E%0A%0A%3Ca%20href%3D%22%23%22%3E%3Cimg%20class%3D%22smaller-image%20thick-green-border%22%20alt%3D%22A%20cute%20orange%20cat%20lying%20on%20its%20back.%20%22%20src%3D%22https%3A%2F%2Fbit.ly%2Ffcc-relaxing-cat%22%3E%3C%2Fa%3E%0A%0A%3Cp%3EThings%20cats%20love%3A%3C%2Fp%3E%0A%3Cul%3E%0A%20%20%3Cli%3Ecat%20nip%3C%2Fli%3E%0A%20%20%3Cli%3Elaser%20pointers%3C%2Fli%3E%0A%20%20%3Cli%3Elasagna%3C%2Fli%3E%0A%3C%2Ful%3E%0A%3Cp%3ETop%203%20things%20cats%20hate%3A%3C%2Fp%3E%0A%3Col%3E%0A%20%20%3Cli%3Eflea%20treatment%3C%2Fli%3E%0A%20%20%3Cli%3Ethunder%3C%2Fli%3E%0A%20%20%3Cli%3Eother%20cats%3C%2Fli%3E%0A%3C%2Fol%3E%0A%3Cform%20fccfaa%3D%22%2Fsubmit-cat-photo%22%3E%0A%20%20%3Cinput%20type%3D%22text%22%20required%20placeholder%3D%22cat%20photo%20URL%22%3E%0A%20%20%3Cbutton%20type%3D%22submit%22%3ESubmit%3C%2Fbutton%3E%0A%3C%2Fform%3E%0A)

#### Learning|知新
I could use a quote API to imput the quotes' data, or create a parameter to hold the JSON string in ```<script>``` tag. 
#### Questions|疑问
* ```$(document).ready()```。
* 用jQuery写的函数可以放在html文件外部么？
* 如何使用API?
* JSON 数据的读取与处理。
* 学会选择字体及配色。Font and color
* 怎么把twitter功能加到我的文档里？
* 如何使用css给网页添加动画效果？用html 或者 javascript呢？

#####references|参考
* [Ziplin Build a random quote machine](https://github.com/Rafase282/My-FreeCodeCamp-Code/wiki/Zipline-Build-a-Random-Quote-Machine).Ziplin的名言生成器
* add icon to ```<html>``` document [w3school](http://www.w3schools.com/icons/fontawesome_icons_brand.asp).添加社交媒体的标签
* tweet out: using onclick()+window.open()/using <a></a>+$(this).attr('href','...')

