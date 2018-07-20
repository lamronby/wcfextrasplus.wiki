# WSDL Extensions

## Configuration

Declare that you're using the WCFExtrasPlus WSDL extensions by adding a `wsdlExtension` key inside a `behaviorExtension` node inside an `extensions` node in `system.ServiceModel` in your config file:

```
<system.serviceModel>
  <extensions>
    <behaviorExtensions>
      <add name="wsdlExtensions" type="WCFExtrasPlus.Wsdl.WsdlExtensionsConfig, WCFExtrasPlus, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null"/>
   </behaviorExtensions>
  </extensions>
</system.serviceModel>
```

Within the `system.serviceModel` node, inside `behaviors`, inside `endpointBehaviors`, add a `behavior` node and specify a `name` attribute. Inside the new `behavior` node, add a `wsdlExtensions` node and configure the options you want to use. Without any options, WCFExtrasPlus will import external references to reduce the number of separate files that defined your WSDL. This is similar to the _single file_ option, but will work for WSDLs with more than one namespace.
** To override the endpoint URL, set the `location` attribute to a url of your choice.
** To render the WSDL file so that it does not contain external references and is defined in a single file, set the `singleFile` attribute to true.

```
<system.serviceModel>
  <behaviors>
    <endpointBehaviors>
      <behavior name="Sample.WsdlSampleEndpointBehavior">
        <wsdlExtensions location="http://127.0.0.1/Sample/WsdlSample.svc" singleFile="true"/>
      </behavior>
    </endpointBehaviors>
  </behaviors>
</system.serviceModel>  
```

Configure your endpoint(s) to use the endpoint behavior:

```
<system.serviceModel>
  <services>
    <service name="Sample.WsdlSample">
      <endpoint address="" behaviorConfiguration="Sample.WsdlSampleEndpointBehavior" binding="basicHttpBinding" contract="Sample.IWsdlSample"/>
    </service>
  </services>
</system.serviceModel>
```

See the Web.config file in the SampleServer for a sample configuration.
