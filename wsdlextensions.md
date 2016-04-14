# WSDL Extensions

## Configuration

Declare that you're using the WSDL Extras extension by adding this section to your config file:

```
<behaviorExtensions>
  <add name="wsdlExtensions" type="WCFExtrasPlus.Wsdl.WsdlExtensionsConfig, WCFExtrasPlus, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null"/>
</behaviorExtensions>
```

Add an endpointBehavior section and give it a name. Inside the behavior, add a `wsdlExtensions` node and configure the options you want to use. Without any options, WCFExtrasPlus will import external references to reduce the number of separate files that defined your WSDL. This is similar to the _single file_ option, but will work for WSDLs with more than one namespace.
** To override the endpoint URL, set the `location` attribute to a url of your choice.
** To render the WSDL file so that it does not contain external references and is defined in a single file, set the `singleFile` attribute to true.

```
<endpointBehaviors>
  <behavior name="Sample.WsdlSampleEndpointBehavior">
    <wsdlExtensions location="http://127.0.0.1/Sample/WsdlSample.svc" singleFile="true"/>
  </behavior>
</endpointBehaviors>
```

Configure your endpoint(s) to use the endpoint behavior:

```
<service behaviorConfiguration="Sample.WsdlSampleBehavior" name="Sample.WsdlSample">
  <endpoint address="" behaviorConfiguration="Sample.WsdlSampleEndpointBehavior" ... />
</service>
```

See the Web.config file in the SampleServer for a sample configuration.
