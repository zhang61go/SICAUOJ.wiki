#TaskPool FAQ

### Microsoft commends to modify
* To avoid disclosing metadata information, before deployment, please set the following value to `false`

```
<serviceMetadata httpGetEnabled="false" httpsGetEnabled="false" />
```

* To receive fault exception details for debugging, the following values are set to `true`. Set to `false` before the deployment to avoid disclosing exception information.

```
<serviceDebug includeExceptionDetailInFaults="false" />
```

* To browse the Web while debugging the application root directory, the following values are set to `True`. Prior to deployment, set this value to `False` to avoid disclosing Web application folder information.

```
<directoryBrowse enabled="false" />
```

### Deploy Nodes and Middleware in difference network:

If you use Azure like web service as middleware server, you might need add follow code to `system.serviceModel` > `services`:

```
<service behaviorConfiguration="metadataBehavior" name="TaskPool.TaskPool">
  <endpoint binding="wsHttpBinding" bindingConfiguration="NoneSecurity" contract="TaskPool.ITaskPool"/>
</service>
```

and delete follow code:

```
<service behaviorConfiguration="metadataBehavior" name="TaskPool.TaskPool">
  <endpoint binding="wsHttpBinding" contract="TaskPool.ITaskPool"/>
</service>
```

add these code after `protocolMapping`:

```
<bindings>
  <wsHttpBinding>
     <binding name="NoneSecurity"  maxBufferPoolSize="12000000" maxReceivedMessageSize="12000000" useDefaultWebProxy="false">
        <readerQuotas maxStringContentLength="12000000" maxArrayLength="12000000"/>
        <security mode="None"/>
     </binding>
  </wsHttpBinding>
</bindings>
```

Finally, you should stop your node services, modify two config files, add `<security mode="None" />` after `<binding name="WSHttpBinding_ITaskPool">`.

### Limit Request IP Address:
If you want to limit client IPs, you can add follow code as `system.webServer` node:

```
<security>
  <ipSecurity allowUnlisted="false">
    <clear/>
    <add ipAddress="127.0.0.1" allowed="true"/>
  </ipSecurity>
</security>
```

### Request fail or too busy:
Please test the network reliability between nodes and middleware. If middleware has reported too busy, please evaluate your nodes heartbeat pack number, or there are too many nodes to connect a weak middleware server, you need to upgrade your middleware server's hardwares or just turn off unnecessary nodes(shut down nodes' operating system).

### Performance Requirements for TaskPool
Performance requirement should base on the number of nodes. If you just have one node here, you can install WebApp, TaskPool and Node Services all in one server. But if you have many nodes, you need to spread the pressure across multiple TaskPool.

Each node will request TaskPool about 20~25 times/minute at spare time(it has no relationship to max task number), up to 60~120 times/minute when busy(depend on server's performance).