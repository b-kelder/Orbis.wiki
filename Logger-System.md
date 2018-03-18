# Components
* **Log**
  * **Objective**: holds the item to log, type and timestamp
  * **Type**: class
  * **Namespace**: Orbis.Events
* **Logger**
  * **Objective**: used to create logs
  * **Type**: class
  * **Namespace**: Orbis.Events
* **LogWriter**
  * **Objective**: used to export logs
  * **Type**: class
  * **Namespace**: Orbis.Events
* **Writer**
  * **Objective**: export handlers: TextFileWriter/XMLFileWriter
  * **Type**: class
  * **Namespace**: Orbis.Events.Writers
* **ILogWriter**
  * **Objective**: interface used for export handlers
  * **Type**: interface
  * **Namespace**: Orbis.Events.Writers
* **DeviceWriterHelper**
  * **Objective**: helper to writer to device of user
  * **Type**: Abstract class
  * **Namespace**: Orbis.Events.Helpers

# Export Handler
This system supports the usage of custom export handlers to create your own export logic

1. Create an object which uses the "ILogWriter" interface
2. For actions that require the writing to the device of the user, the DeviceWriterHelper can be used
3. Create your own export logic
4. Use the interface method "void Write(List<Log> logs);" to perform the export
5. Add your export handler to the LogWriter  
`Events.LogWriter logWriter = new Events.LogWriter();`  
`logWriter.AddWriter(yourExportWriter);`

# Example
`// Create logger and write text to log`  
`Events.Logger logger = new Events.Logger();`  
`logger.AddLog("The kingdom of the idk Tribe has fallen!");`  
`logger.AddLog("The war has started", "war");`

`// Create two writers to export to text and xml files`  
`Events.Writers.TextFileWriter fileWriter = new Events.Writers.TextFileWriter();`  
`Events.Writers.XMLFileWriter xmlWriter = new Events.Writers.XMLFileWriter();`

`// Create a logWriter`  
`Events.LogWriter logWriter = new Events.LogWriter();`  
`logWriter.AddWriter(fileWriter);`  
`logWriter.AddWriter(xmlWriter);`

`// Write the log`  
`logWriter.Write(logger.GetLog());`