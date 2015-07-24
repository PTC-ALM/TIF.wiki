TIF is built in [Netbeans](https://netbeans.org/) 8.02.

The TIF workbench obviously manipulates XML files that conform to the TIF schema. The code uses JAXB to 
create a set of Java wrapping classes from the TIF.xsd to enable marshalling and unmarshalling of
XML to and from the object model.

The ant script `projectBuilder.xml` is use to generate the wrapping classes. A convenience batch script `gen-src.bat' makes this a bit easier.

`ant -f projectBuilder.xml generate-sources`

[[Building TIF]]
