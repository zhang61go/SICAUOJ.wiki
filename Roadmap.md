# History

This online judge system is based on Microsoft .NET Framework, created by Johnwii.Chang at Sep. 2015. At first it's aimed to enhance the game of ACM in SICAU, and done it successfully in 14/Nov./2015. This system is a distributed online judge system, for author's graduation project.

Now this project is still running on SICAU's server and used for daily work's judging and competitions. SICAU OJ has three edition from 1.3 on.

* IIS edition - stopped

SICAU OJ 1.0/1.1 are pure IIS edition, all transactions are worked by IIS. Judger and compiler should run as administrator and system will be exposed to the risk. To solve this problem, 1.2 version include separate transaction, but it seems not good. This version stopped at Sep. 2015.

* Distribution edition - **main, here**

SICAU OJ 1.3.x version are distributed system. Judgers and compilers can run at many servers and go like clockwork. Node server will connect middleware to acquire task and acknowledge it after transactions. This version is handled by origin author and you will get this version here.

* WingStudio edition

Customized by WingStudio, a studio of Information and Engineering Institute. This version only worked in SICAU, maintained by WingStudio .NET department.

# Change Log

## Version 2.1.3
1. For more information about node, add some new properties into node class.
1. IP will be compared before access into node list.
1. Language packs' translation fixs.
1. UI fixs.

## Version 2.1.2
1. Improve the efficiency of using WCF requests and reduce the 50% request to reduce pressure on middleware.
1. Dealing with the WCF service too busy errors cause the nodes to crash.
1. Fixed node, there was deviation of the data report.

## Version 2.1.1
1. Complete internationalization.
1. Complete description of each project.
1. Solve the problem that may be due to errors leading to task cannot be correctly removed from the processing queue.
1. In order to ensure the safety of login, use AntiForeignKey.
1. Add funder (SAdmin) role, old Admin role cannot edited compilers and nodes, admin groups.
1. Change the internal state of the node message formats: AC, PE, RE, TLE, MLE, CS, CE, WC, CA, RA.

## Version 2.1.0
1. Start globalization project, no specific language will be used in WebApp project. 
1. Fixd the problem about new account, new group will display wired coz information incomplete.
1. Added EmailConfigurationProvider class to provide email information from Web.config file.
1. Added GenMail method to UserController and reduced/merged some methods into one method, using http request to render email.

## Version 2.0.0
1. Added Node class and enhanced the Compiler class.
1. Merged Nodes' configurations into server/database, Serv.config is ancient now.
1. Added IamOnline method to initialization node information, and add node into database if there is no record related to requester.
1. Added IWereOnline method to report node status.
1. Modified the node servers, task pool projects' name and namespace.

_We just provide 2.0 change logs here. SICAU OJ Github version just started at 2.1.2._