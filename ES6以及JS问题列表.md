* [自学前端教程](https://www.khanacademy.org/)。
* 关于es6和es2015的关系，请看阮一峰的[ECMAScript6入门](http://es6.ruanyifeng.com/#docs/intro#ES6-与-ECMAScript-2015-的关系)中关于该问题的描述。个人认为es6和html5的命名性质一样，只是一种标准的名称。而这种标准也在不断的升级中。
* [关于es6中的几个特性介绍](https://webapplog.com/es6/)
* js的function内有一个特殊的变量arguments，它很像数组，但是不是数组，可以通过如下方法来验证，可以发现arguments对象只是一个含有length属性的Object。
```javascript
function test(){
    console.log(JSON.stringify(arguments));
}
test(1, 2, 3); //{"0":1,"1":2,"2":3}
console.log(JSON.stringify([1, 2, 3])); //"[1,2,3]"
```
* [js处理Cookie的库](https://github.com/madmurphy/cookies.js)，也可以查看[flash如何获取cookies的处理方法](https://stackoverflow.com/questions/109580/how-do-i-access-cookies-within-flash)。
* [帧的研究](https://aerotwist.com/blog/the-anatomy-of-a-frame/)。
* [侦测dom ready事件](https://stackoverflow.com/questions/1795089/how-can-i-detect-dom-ready-and-add-a-class-without-jquery/1795167#1795167c)。
* [domcontentloaded 和 load 事件的差异](https://stackoverflow.com/questions/2414750/difference-between-domcontentloaded-and-load-events)。
* [script中的async和defer属性](https://stackoverflow.com/questions/10808109/script-tag-async-defer)。
* [setTimeout(0) 和 setImmediate() 的区别](https://www.nczonline.net/blog/2011/09/19/script-yielding-with-setimmediate/)
* [在JQuery中判断指定元素是否显示](https://stackoverflow.com/questions/178325/how-do-i-check-if-an-element-is-hidden-in-jquery)
* [js代码中的function前的感叹号是什么含义？](https://stackoverflow.com/questions/3755606/what-does-the-exclamation-mark-do-before-the-function/5654929#5654929)