## *CSRF vulnerability with no defenses*
>无任何防护措施的 CSRF 漏洞
此实验的难度为：APPRENTICE（入门级）

*This lab's email change functionality is vulnerable to CSRF.*
本实验的修改邮箱功能存在 CSRF 漏洞。
*To solve the lab, craft some HTML that uses a CSRF attack to change the viewer's email address and upload it to your exploit server.*
要完成本实验，你需要编写一段 HTML，利用 CSRF 攻击访问者的账号，修改其邮箱，并且将这份 HTML 上传到你的攻击服务器。
*You can log in to your own account using the following credentials: `wiener:peter`*
你可以使用如下账号密码登录自己的账户：用户名`wiener`，密码`peter`
### 环境观察：
一个简单的小网页，似乎有几个小功能......（截图刻意保留了边框，这样你才知道这是一个网页）

![1.png](../images/lab1/1.png)

### 那就开始操作？
>很明显，为了使CSRF奏效，那么我们的“受害者”（用户）就必须登录这个网页。
所以我们先暂时扮演受害者，在这个网页上登录的账号吧~🎶

点击页面右上角 **My account**，输入题目给出的账号和密码：

![2.png](../images/lab1/2.png)

>好的，我们的“幸运观众”成功登录了网页，并且进入到了一个修改邮箱的表单页面。
而非常不妙（对攻击者来说就很妙了）的是，设计这个修改邮箱的页面的程序员非常的不小心，这个页面没有对CSRF做任何的防护，给了我们大大的可乘之机！

![3.png](../images/lab1/3.png)

这个时候我们打开浏览器的Brup代理，让我们的BrupSite软件可以抓包到这位用户的每一位HTTP请求。
