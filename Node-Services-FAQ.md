# Node Services FAQ

### Deploy Nodes and Middleware to difference network:
See http://prpr.pro/?go=d644f.

### Work Directory Setting
You should set a directory for node services. You'd better add `\` after a path.

### Middleware fails
The information will be still try to send to middleware, and threads will be blocked till the middleware is ready.

If threads meet fatal errors, this task will be removed from tasks list. This problem might cased by mistake work directory or a missing files.

### Language Supports
You should keep compiler or interpreter at the same path on every node server! Before you enable a new language, you should ensure all nodes have configured.

### Node services closed
Node services won't close by oneself unless middleware let it crash. If your node services are closed, there might have ran a node has the same identifier. Just modify the new node services' name.

If you just stopped the node services, you should make it cool within next 1 minute.

### I can't manage my node via WebApp

You might type any `.` into service names.