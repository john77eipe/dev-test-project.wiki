Welcome to the dev-test-project wiki!

This project is structured and developed to be extensible and flexible.

* Commons-cli is used to add additional optional arguments if necessary. The city name could be mentioned like `java -jar GoEuroTest.jar "Berlin"` or `java -jar GoEuroTest.jar -C="Berlin"` or `java -jar GoEuroTest.jar --city="Berlin"`.  Additional options like location of the folder to be used, file type and File Writer class implementation could be specified.

* The task of extracting relevant content from JSON and building the beans is separated and made extensible. This helps to build a new set of content from the JSON response if needed without modifying the existing class.

* The task of writing the bean to a file is also separated and decided during runtime using a factory class. This helps to change the output file type to XML, etc. in future by providing the implementation class during runtime.

* Client specific logger messages are printed. The exceptions are wrapped and thrown to the top most layer where the whole stack trace gets printed to the error stream.


