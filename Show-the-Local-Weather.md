###Show the Local Weather|天气预报器
#### Objective|目标
Build a web page with a function of showing the local weatehr. Here are some examples:[FCC:Random Quote Machine](http://codepen.io/FreeCodeCamp/full/bELRjV)
#### User story|要做到的功能
- [x] I can see the weather in my current location.
- [x] I can see a different icon or background image.
- [x] I can push a button to toggle between Fahrenheit and Celsius.

#### Notes|思路
html | javascript  | css
------------ | ------------- | ------------
```<h1>title</h1>```| using api to get weather datas | 1.position
```<div class="quoteContainer"></div>``` | ```var quotes=[{},{}...]``` | 2.backgroun-color changing and animation
```<button class="but" onclick="getQuote()"></button>``` |  | 3.
ps:
1.using [local weather API](https://openweathermap.org/current#geo) to get the weather data。

#### Review|温故
* To fetch JSON from website(url), one could use jQuery ```$.getJSON(url,function(json){})```;


#### Learning|知新
* Inorder to get the Geolocation from desktop, I should set the localhost. Here is the [detailed tutorial](http://miaowm5.github.io/RMMV-F1/page/01_11_08.html).
* ```getCurrentPosition()``` and ```watchPosition()``` no longer work on insecure origins in chrome. To solve this problem, one could add "https://" in front of the url. Another way to do this is using a position API[http://ip-api.com/json](http://ip-api.com/json) to get the location. 
* add the weather awesome icon in the page, using references from [https://erikflowers.github.io/weather-icons/](https://erikflowers.github.io/weather-icons/) or [https://erikflowers.github.io/weather-icons/](https://erikflowers.github.io/weather-icons/)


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

