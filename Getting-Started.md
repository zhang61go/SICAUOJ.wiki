This page shows you how to install SICAU OJ on Windows. To learn how to publishing apps to IIS, see IIS documents.

**In this article:**

* Before Installing
* Configure DbContext and Email Setting
* Installing WebApp and TaskPool
* Configure Node Communication Configuration
* Install Node Services
* The Last Step

## Before Installing

Before installing, you should enable your IIS and WCF components in Windows. To run SICAU OJ, you'd better use Microsoft Windows latest settable version.

#### WebApp, Middleware, Node
.NET Framework 4.6, NT 6.1 or later

#### Database
SQL Server 10 or later

## Configure DbContext and Email Setting

First of all, you need configure the web.config file:

There are two files named Web.config, so you need to do that separately.

#### OJ_WebApp
OJ_WebApp configuration file need modify `Email` attribute and `DbContext` attribute with your real information.
You should provide your email account, email service provider’s smtp server address, port and whether it need SSL support or not. (You’d better not choose SSL one).
```
  <EmailConfigurationProvider name="Sender Name" account="Email Address" password="Password" server="SMTP Server Address" port="SMTP Server Port" isSSL="false"/>
```
> Such as my email account is `author@sicauoj.com` and server is `smtp.sicauoj.com`, port is `21`, no SSL required, my password is `123456`, and my site name is `SICAU OJ`, so I can configure it with:
```
  <EmailConfigurationProvider name="SICAU OJ" account="author@sicauoj.com" password="123456" server="smtp.sicauoj.com" port="S21" isSSL="false"/>
```

Database context is pretty easy. Just ask for your DB administrator to get connection information, and type your connection information with ADO.NET format after `Database=`.
```
  <connectionStrings>
    <add name="OJ_WebAppContext" connectionString="Server=(localdb)\\MSSQLLocalDB;Database=_CHANGE_ME;Trusted_Connection=True;" providerName="System.Data.SqlClient" />
  </connectionStrings>
```

#### TaskPool
TaskPool configuration file just need you copy ADO.NET connection string, which you just typed into WebApp configuration file, after `Database=`.

## Installing WebApp and TaskPool

And then you need to generate database. You have two ways to generate your database:

1.Using sql script provided [here][1] and then you will get an account with email `author@sicauoj.com` and password `123456`. You can login system with information what you just know.

2.You can generate your database using Entity Framework. You should download source code via Github and open solution file with Visual Studio latest version. Just modify your web.config configuration file with description what I had been said before. Open nuget package console and type:

`add migration initialization`

and then type:

`update database`

After running, database will be generated. And you should know, the database is empty, so you need to add an account into Users table, just input with your real information. Be careful, we use some methods to protect users’ password, so you can’t type your password without any encryption, go [here][2](English) to generate your database password.

After that, you can deploy SICAU OJ website and TaskPool web service.

## Configure Node Communication Configuration

Finally, you can install node services.

One node need both two services, and they two services should have the same identifier. Identifier of node service will calculate begin at the second char of service file name and end with the last char of name, but we will delete all “.exe” in your identifier and don’t put any “.” symbol in your filename.

> For example, your compile service can be named with “c12345.exe” and judge service can be named with “j12345.exe”, they both have the same identifier — 12345.

After your rename, open Judger.config or Compile.config(they both are the same), find `configuration` > `client` > `endpoint`, you can see an address attribute. Edit it with your TaskPool web service’s .svc file url,

> such as http://10.2.132.191:8086/TaskPool.svc

You need also rename .config file which you just modified, you need two copies of this file, the one should named as compileserviceprogramname.config, another one should named as judgeserviceprogramname.config.

> For example, we have “j12345.exe” and “c12345.exe” service programs, so we need “c12345.exe.config”, “j12345.exe.config” files here, they two have the same content.

## Install Node Services

#### Install Node Programs

Now you can install the services files. Run cmd.exe as administrator and then type: 

`cd C:\Windows\Microsoft.NET\Framework64\v4.0.30319`(x64)

`cd C:\Windows\Microsoft.NET\Framework\v4.0.30319`(x86)

and the type:
`InstallUtil `(there is a space after word)

drag your compile service program into cmd window and press return, and type

`InstallUtil `

again, drag your judge service program into cmd window and press return(Don’t close cmd.exe window, the next step will use it). If there is no exception, your operations are successful.

#### Add windows accounts and configure your services

The next operations are create two Windows accounts, the one is administrator and the other one is basic account. Find a folder or partition to restore files created by services. And only allow basic account read and execute(and permissions attached), no any more permissions it will get. Forbidden other partitions’ all permissions.

After configuration, type

`services.msc`

into cmd window you just opened, you will see a new window called "Services", find out the services you just installed, and right-click compile service’s name and select `Property` > `Login`, click This account radio button and type 

`./{username}` (`{username}` is administrator account name you just created)

type the account password twice into follow text box, and then click ok. The judge service has the same workflow but you should replace `{username}` with basic account name.

#### Start services

The last step is start your service. right click service and choose start.

## The Last Step

Till here the system is configured. But no user commit will pushed to node to compile and judge. Why? Because you don’t enable the node.

Login your SICAU OJ system and select `System Tools` > `Manage Node` you will see all nodes which are active in one minutes. Find out node which is just added, and click `Edit` button, browser will show you a from to configure your node information.

Please type the real work directory path into text box(e.g.: `D:\`), set parallel works number, set interval into Heartbeat field(unit is ms), after all please ensure your information is correct, if there is no problem, check the check box and click “Submit” button.

Till now, your system is running now. You can do any test before using.

## Languages!

Don’t forget to add some languages support! Click here to learn about languages supporting in SICAU OJ.

[1]:http://prpr.pro/?go=525f6
[2]:http://prpr.pro/?go=fa211