#FAQ 
#常见问题


What is the purpose of Copr?
-
It is build system. Available for everybody. You provide src.rpm, Copr provides yum repository. You just need a ​FAS account. You can use it for upstream builds, for continuous integration, or to provide yum repos for user for your project if you are not yet in Fedora.

Copr是做什么的？ 
- 
是构建系统。每个人都可以(免费)使用。您提供 src.rpm ，Copr 提供 yum 源。你只需要一个 FAS 帐户。你可以用它为上游构建，持续集成，或者为您的项目用户提供 yum 源(如果你还没有开始用Fedora)。

What I can build in Copr?
-
You agree not to use Coprs to upload software code or other material ("Material") that:

you do not have the right to upload or use, such as Material that infringes the rights of any third party under intellectual property or other applicable laws;
is governed in whole or in part by a license not contained in the list of acceptable licenses for Fedora, currently located at ​https://fedoraproject.org/wiki/Licensing, as that list may be revised from time to time by the Fedora Project Board;
is categorized as a "Forbidden Item" at ​https://fedoraproject.org/wiki/Forbidden_items, as that page may be revised from time to time by the Fedora Project Board;
is designed to interfere with, disable, overburden, damage, impair or disrupt Coprs or Fedora Project infrastructure;
violates any rules or guidelines of the Fedora Project; or
violates any applicable laws and regulations.
It is your responsibility to check licenses and to be sure you can make the resulting yum repo public.

If you think that some repo may be violating license, you can raise legal flag - there is dedicated text area in each project and notifications are send to admins and we will act accordingly.

It would be nice if you state license of your packages in Description or Install instructions.

我（不）可以用 Copr 做什么?
-
###您同意不使用 Coprs 上传软件代码或其他如下材料：

您没有权利上传或使用 侵犯了任何第三方的知识产权或其他适用法律 的材料；

所属于非 [Fedora 可接受的许可列表](https://fedoraproject.org/wiki/Licensing:Main?rd=Licensing#Good_Licenses) 外的一份或部分许可 (该列表可能会不时由 Fedora 项目委员会修改)；

被归类为 [禁止项目的](https://fedoraproject.org/wiki/Forbidden_​​items)(可能会不时由 Fedora 项目委员会修改)；

旨在干扰，终止，过载损坏，损害或破坏 COPRS 或 Fedora 项目基础设施的；

违反 Fedora 项目的任何规则或准则的；

违反任何适用的法律和法规的。

检查 许可 是您的责任，请确保您的公开 repo 源不违反相关法律法规。

如果你认为某些 repo 可能会违反许可，您可以点击 法律标志 - 每个项目有专用文本区域，通知会发送给管理员并将采取相应的行动。

如果您能够在介绍或安装指南中声明包许可证，想必是极好的。


How can I enable a Copr repository?
-
See HowToEnableRepo

How can I package software as RPM?
-
There are several tutorials:

​Packaging Workshop (video)
​How to create an RPM package
​Creating and Building Packages
​How To Make An RPM With Red Hat Package Manager (video)
​http://www.rpm.org/max-rpm/
​Getting Started with RPMs (RH subscribers only)
Can I build for different versions of Fedora?

Yes. Just hit "Edit" tab in your project and select several chroots, e.g. "fedora-19-x86_64" and "fedora-18-x86_64". And then you just submit one src.rpm and your package will be built for both Fedoras. You can build for EPEL as well.

Can I have more yum repositories?
-
Yes. Each user can have more than one project. And each project have one yum repository - to be more precise one per chroot.

我可以有多个yum源吗?
-
当然。每个用户可以拥有多个项目。每个项目有一个yum源-更准确的说是一个[chroot](http://zh.wikipedia.org/wiki/Chroot)。

Can I submit more builds at once?
-
Yes. Just separate them by space or new line. However we do not guarantee build order.

我可以一次提交多个编译吗?
-
当然。仅需用空格或者换行分开它们。尽管我们不确保编译顺序。

What happens when I try to build the same package of the same version again?
-
Your new package will be skipped and marked as built successfully. That is mainly because we are saving user's time and the build power by building just packages of new version. That enables user to submit the same build query as usual while changing just some of their packages. If you need to have your change built, please provide a package with bumped up version.

Can I depend on other packages, which are not in Fedora/EPEL?
-
Yes. They just need to be available in some yum repo. It can be either other Copr repo or thirdparty yum repo (e.g jpackage). Click on "Edit" in your project and add them into "Repos" field. Packages from your project are available in build time as well. But just from that project you are building into. Not from your others projects.

Can I give access to my repo to my team mate?
-
Yes. If somebody want to build into your project and you want give hime access, just point him to your Copr project page, he should then click on "Permission" tab. And request permission he want. "Builder" can just submit builds. "Admin" can approve permissions requests. You then navigate to the same "Permission" tab and either approve or reject the request.

Do you have command line client?
-
Yes. Just do yum install copr-cli and learn more by man copr-cli.

Do you have an API?
-
Yes. See link in footer of every Copr page. Or jump directly to the ​API page.

How long do you keep the builds?
-
We keep the last successful build from each package indefinitely. All other builds (old packages, failed builds) are deleted after 14 days.

How is Copr pronounced?
-
In American English Copr is pronounced /kä'pər/ like the metallic element spelled "copper".

Why another buildsystem?
-
We didn't start off to create another buildsystem. We originally just wanted to make building third party rpm repositories easier. But after talking to the koji developers and the developers who are building packages for CentOS we realized that there's a need for a maintainable, pluggable, lightweight build system.

Did you consider OBS?
-
Yes, we did. See ​Copr and integration with Koji and ​Copr Implemented using OBS And the ​mailing list discussion, as well as the ​conclusion.

Can I get notifications from Copr builds?
-
Yes, you can. Enable email/irc/android notifications at ​Fedora notifications service.

What Copr means?
-
Cool Other Package Repositories

Copr是什么意思?
-
又一个酷包源

How can I tell yum to prefer Copr packages
-
If for some reason you build package with the same version-release in Copr as are distributed in official repos (which is discouraged - you should bump up release) and you want to tell yum to prefer Copr packages over distribution ones, then you you should also add cost=900 to the .repo file.

Can Copr build directly from git?
-
No. But there are some tools which can create src.rpm from git repository and send it to Copr:

1) ​Tito (​blog post)

2) ​dgroc (​blog post)

How to get notification about finished build?

See this ​blog post.

Why Copr does not download my updated package?
-
Sometimes people are reporting that they updated they src.rpm file, submit the new build, but Copr is still using the old one src.rpm. This is not true and in fact is caused by two things. First: you change src.rpm file, but did not bump up release (bad boy, you should do that). As consequence the resulting files have the same URL, so your browser does not bother to fetch new log files and server those files from its cache. Thefore you are still seeing old content from previous task. You should press Ctrl+Shift+R to invalidate your cache and reload page

I have a problem. I need to talk to a human
-
We do not provide support per se, but try your luck here: ​https://fedorahosted.org/copr/wiki#Communications

我有一个问题需要找人解决
-
我们本身不提供支持服务，但你可以在 [IRC](http://irc.fdzh.org) 试下运气。