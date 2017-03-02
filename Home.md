在我们之前学习的前端代码编写过程中，总是通过HTML与CSS来进行页面布局，而使用JS来控制页面逻辑，因此，我们习惯于在JS中来操作页面元素，如一下代码，我们希望在页面加载完毕后，更改DIV内的内容：

<body>
     <div id="div"></div> 
 </body>
 <script>
     document.getElementById("div").innerHTML="你好，AngularJS";
 </script>
