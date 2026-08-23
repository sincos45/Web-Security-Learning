## 知识点汇总：跨站请求伪造（CSRF）
### 1.什么是CSRF?
>*Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform. It allows an attacker to **partly** circumvent the same origin policy, which is designed to prevent different websites from interfering with each other.* 
跨站请求伪造（简称 CSRF）是一种 Web 安全漏洞，攻击者可利用该漏洞诱使用户执行并非用户本意的操作。该漏洞能让攻击者部分绕过**同源策略**；而同源策略的设计初衷，就是防止不同网站之间互相干扰。
>

该漏洞的主要思路就是：不去直接篡改原网站，另做一个钓鱼网页。利用用户浏览器的特性，在用户不知情的情况下，**借用用户浏览器自带的身份凭证，冒充用户向原网站提交请求，完成操作；**

### 2. CSRF有什么危害？
>*In a successful CSRF attack, the attacker causes the victim user to carry out an action unintentionally. For example, this might be to change the email address on their account, to change their password, or to make a funds transfer. Depending on the nature of the action, the attacker might be able to gain full control over the user's account. If the compromised user has a privileged role within the application, then the attacker might be able to take full control of all the application's data and functionality.*
在一次成功的 CSRF 攻击中，攻击者会诱使受害用户在非自愿的情况下执行某项操作。例如，该操作可能是修改账号绑定邮箱、修改密码，或是进行资金转账。根据操作本身的性质不同，攻击者有可能获取该用户账号的完全控制权。倘若被攻陷的用户在应用程序中拥有特权权限，那么攻击者就有可能掌控该应用全部的数据与功能。
>
CSRF 本身不会提升权限，它只能**完完全复用受害者当前拥有的权限**。受害者权限越高，攻击造成的破坏上限就越高。
* 如果是普通用户账号，拿到的就是普通权限：CSRF 能干的，就只是这个普通用户能干的事：改自己的邮箱、改自己密码、给自己账号转账、以自己名义发帖。危害仅限于**这个账号本身**，祸害不到别的用户。
* 如果是管理员/超级权限账号，即目标网站的管理员在登录后台的状态下，访问了黑客的恶意网页。那么 CSRF 就可以执行管理员能做的全部操作：新建管理员账号、删除全站数据、修改网站配置、查看所有用户信息。此时受害的不再是一个账号，而是**整个网站和全部用户**。

由上可知，CSRF的威力还受到以下两点限制：
- **不能越权**：黑客不能通过 CSRF 做受害者本身做不到的事情。比如普通用户没有删除全站数据的接口，就算遭到 CSRF 攻击，也无法删除全站数据。漏洞不会凭空创造出新权限，只是复用现有权限。
- **危害 = 受害者的权限 × 网站提供的接口能力**
哪怕你是管理员，如果网站接口只允许修改自己的头像，没有提供新增管理员、删数据的接口，CSRF 也做不了破坏性操作。只有接口本身就存在高危动作，攻击才有杀伤力。

### 3.CSRF是怎么工作的？
#### 需要的条件？
>For a CSRF attack to be possible, three key conditions must be in place:
要实现一次 CSRF 攻击，必须同时满足三个关键条件：
***A relevant action.*** There is an action within the application that the attacker has a reason to induce. This might be a privileged action (such as modifying permissions for other users) or any action on user-specific data (such as changing the user's own password).*
**存在可利用的目标操作**
应用程序中存在攻击者想要诱导用户执行的操作。该操作可以是特权操作（例如修改其他用户的权限），也可以是针对用户私有数据的任意操作（例如修改用户自身的密码）。
***Cookie-based session handling.** Performing the action involves issuing one or more HTTP requests, and the application relies solely on session cookies to identify the user who has made the requests. There is no other mechanism in place for tracking sessions or validating user requests.*
**基于 Cookie 的会话处理机制**
执行该操作需要发送一条或多条 HTTP 请求，并且应用**仅依靠会话 Cookie**来识别请求的发起用户。不存在其他用于会话追踪或者校验用户请求的机制。
***No unpredictable request parameters.** The requests that perform the action do not contain any parameters whose values the attacker cannot determine or guess. For example, when causing a user to change their password, the function is not vulnerable if an attacker needs to know the value of the existing password.
**不存在不可预测的请求参数**
执行该操作的请求当中，不包含攻击者无法获知、也无法猜测的参数。举个例子：如果修改密码的接口需要传入用户当前旧密码，而攻击者不知道旧密码，那么该功能就不存在 CSRF 漏洞。
>
#### 神秘小故事
在某个古代王朝，皇帝久居深宫不出，如果想要办事，他会这样联系内阁和朝廷：颁布一道**圣旨**，圣旨上除了写命令的内容外，还会盖有皇帝的**玉玺**，然后让人送出寝宫，传达给内阁和朝廷。
而内阁在接到宫内传出的圣旨后，就会有如下流程处理：
>**确认圣旨上是否有皇帝的玉玺**，如果有，忠实地安排朝廷执行旨意，如果没有，说明是“伪诏”，拒不执行。
>
皇帝久居不出，朝廷难免出现巨大的权力真空，朝中有位权臣趁机大肆滥权，排除异己，把朝政弄得乌烟瘴气，官僚腐败，民不聊生，国家处于危难之际，于是朝廷的几位正直之臣想到了一个“清君侧”的办法，他们伪造了一份诏书，内容是让朝廷有关部门**逮捕、调查并诛杀这位权臣**。
但是圣旨要盖上玉玺才能生效，而玉玺在皇帝手里，怎么办呢？他们暗中联络了一位皇帝的宠妃，皇帝非常信任她，于是正直的大臣们就让宠妃在某一个皇帝宿醉的夜晚，诱导他在伪造的诏书上盖上玉玺，因此成功让皇帝“下诏”，“圣旨”送到了内阁，内阁一看到是圣旨，还有皇帝的玉玺，认定这便是“圣意”，毫不犹豫地执行了，指示有关部门清算了权臣，因此成功完成了“清君侧”。

##### 在这个故事里，“清君侧”的方案之所以奏效，有以下几点：
- 第一、**圣旨的内容必须有实际效用，代表至高无上的皇权，掌握生杀大权。** 如果圣旨的内容只允许写 “今天天气很好，朕的身体不错” 这种毫无意义的废话，就算骗皇帝盖章，也无法达到“借刀杀人”的效果。
- 第二、朝廷确定圣旨真假的手段**只看玉玺，别的什么都不问**。只要圣旨盖上真玉玺，就默认是皇帝本人下的命令，不再核对别的凭证。如果朝廷除了玉玺，还要求圣旨上必须附带皇帝亲笔书写的朱批，就算玉玺是真的，没有朱批，也拒不执行命令。
- 第三、写圣旨需要填写的所有内容，**几位朝臣全部都可以自己编好，没有那种“只有皇帝才能写的内容”**，如果这位皇帝有特殊癖好，下的每道圣旨上面都有一串自己抓阄抓出来的神秘数字，而朝臣们并不知道这串数字是什么，做伪造时没办法复刻完整。就算宫女能骗皇帝盖章，这份圣旨材料不全，朝廷就可能直接驳回。

虽然现实里CSRF的目标就没有故事里的“清君侧”这么友善了，但是它能够发生作用的原理跟故事里的一致的，对应表格如下：
| 故事里的元素 | 对应CSRF技术概念 | 简要说明 |
|---|---|---|
| 皇帝 | **受害用户（victim user）** | 已经登录网站，持有合法身份凭证，拥有对应权限；本次被诱导，无意识执行操作 |
| 玉玺 | **Session Cookie会话Cookie** | 身份凭证；浏览器访问站点时会**自动携带**，服务器以此识别用户身份 |
| 内阁、朝廷 | **Web服务器/后端应用程序** | 接收请求，校验身份，执行业务逻辑 |
| 大臣（正直策划“清君侧”的人） | **攻击者Attacker** | 策划攻击，预先构造好想要执行的操作内容，但是拿不到玉玺，无法自己盖章 |
| 宠妃诱使醉酒皇帝盖章 | **恶意钓鱼网页诱导用户浏览器发起跨站请求** | 用户（皇帝）在不知情的情况下，由自己（浏览器）主动盖上玉玺（带上Cookie）发出请求；攻击者不能直接操作凭证，只能诱导受害者主动完成 |
| 圣旨文书（上面写好逮捕权臣的全部内容） | **攻击者构造好的HTTP请求（URL/表单参数）** | 攻击者提前写好完整操作指令 |
| 条件1：圣旨要有实际权力（可以抓人诛杀，不是废话） | **条件① A relevant action 存在可利用的目标操作** | 应用要有有价值、可被利用的业务接口；如果接口没有实际作用，攻击没有意义 |
| 条件2：内阁判断真假**只看玉玺，不校验别的凭证** | **条件② Cookie‑based session handling 仅依靠Cookie做会话身份校验** | 服务器只依靠Cookie鉴别用户，没有CSRF Token这类二次校验；如果增加“朱批”就代表增加Token防护，攻击失效 |
| 条件3：圣旨全部内容大臣都可以自行编写，不存在只有皇帝才知道的神秘数字 | **条件③ No unpredictable request parameters 不存在攻击者无法预测的请求参数** | 请求所有参数攻击者都可以预先构造；如果存在攻击者猜不到的秘密参数（故事里的神秘数字，对应CSRF Token），攻击失败 |
| 额外要求的“皇帝亲笔朱批 / 皇帝抓阄的神秘数字” | **CSRF令牌（CSRF Token）** | 防御手段，每个会话独有，攻击者无法获取；就算Cookie（玉玺）真实，缺少这个凭证服务器拒绝执行 |
| “清君侧”行动成功 | **CSRF攻击成功执行** | 服务器执行了攻击者期望、但受害者本意并不想执行的操作 |

##### 核心逻辑在于：
> CSRF不是黑客偷走、伪造玉玺（Cookie）。而是写好完整的指令（伪造圣旨），通过圈套诱导受害者本人，**受害者用自己手里合法的玉玺，给黑客写的指令盖章**。服务器只校验玉玺的真实性，就执行操作。

举个例子，假设某应用具备**允许用户修改账号绑定邮箱的功能**。当用户执行该操作时，会发出如下 HTTP 请求：

```hhtp
POST /email/change HTTP/1.1
Host: vulnerable‑website.com
Content‑Type: application/x‑www‑form‑urlencoded
Content‑Length: 30
Cookie: session=yvthwsztyeQkAPzeQ5gHgTvlyxHfsAfE
email=wiener@normal‑user.com
```

该场景满足 CSRF 攻击所需的全部条件：

- **修改用户账号绑定邮箱**这一操作对攻击者具备利用价值。完成该操作后，攻击者通常可以触发密码重置，从而获取该用户账号的完全控制权。
- 该应用依靠会话 Cookie 识别请求的发起用户，不存在其他用于会话追踪的令牌或校验机制。
- 攻击者可以轻易获知执行该操作所需的全部请求参数的值。

当上述条件全部满足时，攻击者就可以构造一个网页，网页内包含如下 HTML 代码：
```html
<html>
    <body>
        <form action="https://vulnerable‑website.com/email/change" method="POST">
            <input type="hidden" name="email" value="pwned@evil‑user.net" />
        </form>
        <script>
            document.forms[0].submit();
        </script>
    </body>
</html>
```

倘若受害用户访问了攻击者的网页，将会发生如下过程：

- 攻击者的网页会向存在漏洞的网站触发一条 HTTP 请求。
- 如果该用户已经登录漏洞网站，浏览器会在请求中自动附带用户的会话 Cookie（前提是未启用 SameSite Cookie）。
- 存在漏洞的网站会按正常流程处理该请求，将其判定为受害用户本人发起，并修改该用户的邮箱地址。

> 
> **注意**
> 尽管 CSRF 通常是结合基于 Cookie 的会话机制来讲解，但在其他场景下同样会产生该漏洞：只要应用会自动向请求中附加用户身份凭证，就可能出现 CSRF，例如 HTTP 基础认证、基于证书的认证。
>

### 4.如何构造CSRF攻击
>*Manually creating the HTML needed for a CSRF exploit can be cumbersome, particularly where the desired request contains a large number of parameters, or there are other quirks in the request. The easiest way to construct a CSRF exploit is using the CSRF PoC generator that is built in to Burp Suite Professional:*
手动编写 CSRF 攻击载荷所需的 HTML 代码会比较繁琐，尤其当目标请求包含大量参数，或是请求存在一些特殊细节时。构造 CSRF 攻击载荷最简便的方式，是使用 Burp Suite 专业版内置的 CSRF PoC 生成器：
>- *Select a request anywhere in Burp Suite Professional that you want to test or exploit.*
在 Burp Suite 专业版中，任选一条你需要测试或利用的请求。
>- *From the right-click context menu, select Engagement tools / Generate CSRF PoC.*
在右键弹出菜单中，选择`Engagement tools（辅助工具）`→`Generate CSRF PoC（生成CSRF概念验证代码）`。
>- *Burp Suite will generate some HTML that will trigger the selected request (minus cookies, which will be added automatically by the victim's browser).*
Burp Suite 会生成一段 HTML 代码，该代码可以触发选中的请求（**不含 Cookie，Cookie 将由受害用户的浏览器自动附加**）。
>- *You can tweak various options in the CSRF PoC generator to fine-tune aspects of the attack. You might need to do this in some unusual situations to deal with quirky features of requests.*
你可以调整 CSRF PoC 生成器内的各项选项，对攻击的细节进行微调。遇到部分特殊场景时，需要通过该操作适配请求的特殊特征。
>- Copy the generated HTML into a web page, view it in a browser that is logged in to the vulnerable website, and test whether the intended request is issued successfully and the desired action occurs.
将生成的 HTML 复制到网页中，使用一个已经登录漏洞网站的浏览器打开该网页，测试目标请求是否成功发出、预期的业务操作是否被执行。

