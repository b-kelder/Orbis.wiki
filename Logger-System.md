# Components
## Objects
* **Class**: Log (holds the item to log, type and timestamp)
* **Class**: Logger (used to create logs)
* **Class**: LogWriter (used to export logs)
* **Class**: Writer (export handlers: TextFileWriter/XMLFileWriter)
* **Interface**: ILogWriter (interface used for export handlers)
* **AbstractClass**: DeviceWriterHelper (helper to writer to device of user)
## Namespaces
* All components of the logger are in the root namespace "Events"
* All helpers are in the "Orbis.Events.Helpers" namespace
* All writers (including ILogWriter ) are in the "Orbis.Events.Writers" namespace

# Export Handler
This system supports the usage of custom export handlers to create your own export logic
## Usage
1. Create an object which uses the "ILogWriter" interface
2. For actions that require the writing to the device of the user, the DeviceWriterHelper can be used
3. Create your own export log within the "Write" method
4. Add your export handler to the LogWriter  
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