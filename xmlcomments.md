# XML Comments

## XML Documentation

To include XML comments in the rendered WSDL, the server project build configuration needs to be configured to generation XML documentation. For instructions on how to do this, see here: [Enabling XML Comments File Generation](https://ewsoftware.github.io/XMLCommentsGuide/html/57C91630-95D6-4E3E-AF24-3415CC569AC8.htm#Setup)

Once the above has been done, the XML comments file will be generated each time the project is built.

## Server Side

Place an `[XmlComments]` attribute on your service contract (The interface marked with the `[ServiceContract]` attribute) and place xml comments on any service operation or DataContract you want to document:

    [XmlComments]
    [ServiceContract]
    public interface IWsdlSample
    {
        /// <summary>
        /// This is a simple operation without input parameters.
        /// </summary>
        /// <returns>The operations returns a string</returns>
        [OperationContract]
        string Operation1();
    }

    /// <summary>
    /// A basic class marked with [DataContract]
    /// </summary>
    [DataContract]
    public class DataContractSample
    {
    ...
    }

## Client Side

To configure clients to use the custom importers, you should first add a reference to the WCFExtrasPlus assembly on the client and then add a section to the client app.config file.

To generate XML comments from WSDL documentation on the client add the following section to your app.config file:

    <system.serviceModel>
      <client>
        <metadata>
          <wsdlImporters>
            <extension type="WCFExtrasPlus.Wsdl.Documentation.XmlCommentsImporter, WCFExtrasPlus" />
          </wsdlImporters>
        </metadata>
      </client>
    </system.serviceModel>

To fine tune the WSDL comment import process you can add an <xmlComments> section to the app.config. See the SampleWCFClient app.config file for details.
