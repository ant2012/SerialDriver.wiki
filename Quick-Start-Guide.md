1) Requirements

Hardware: 
- Arduino based device
- Computer (like RaspberryPi) wired to arduino serial port and ready to run java application

Software:
- Oracle JDK 1.7
- Java IDE (IntelliJIDEA is native for this project)
- RXTX java library for your platform (see http://rxtx.qbang.org/)
- Log4j java library

2) Configure IDE
- Fork SerialDriver project or use jar
- Link SerialDriver to your project as module or jar as library

3) Learn 2wd classes Example and write out same classes for your hardware

4) Start SerialService:

>SerialHardwareDetector serialHardwareDetector = new SerialHardwareDetector(workPath);
>
>SerialDriver serialDriver = serialHardwareDetector.getSerialDriver();
>
>PriorityBlockingQueue<Command> commandQueue = new PriorityBlockingQueue<Command>();
>
>SerialService serialService = new SerialService(serialDriver, commandQueue);
>
>Thread serialServiceThread = new Thread(this.serialService);
>
>serialServiceThread.start();


5) Put "Tractor-style" or "Vector-style" commands to commandQueue object.

Have fun )

PS: See [WebRC project](https://github.com/ant2012/WebRC) to learn how to use SerialDriver.
