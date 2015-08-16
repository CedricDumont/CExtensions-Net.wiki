This page explains how to create a DBContext filled with some data from an xml file

Let's say you have the folowing xml file structure extracted from your database or using some convenient method we provide : 

```xml
    <Root>
      <AUTHOR>
        <AUT_ID>1</AUT_ID>
        <AUT_FIRSTNAME>John</AUT_FIRSTNAME>
        <AUT_LASTNAME>DOe</AUT_LASTNAME>
        <AUT_EXPERIENCE>12</AUT_EXPERIENCE>
      </AUTHOR>             
      <POST>
        <Post_Id>1</Post_Id>
        <Subject>First Text</Subject>
        <Body>Some Text here</Body>
        <AUT_ID>1</AUT_ID>
      </POST>        
      <POST>
        <Post_Id>2</Post_Id>
        <Subject>Second Text</Subject>
        <Body>Some other description</Body>
        <DateCreated>4/05/2015 00:00:00</DateCreated>
        <AUT_ID>2</AUT_ID>
      </POST>     
    </Root>
```            

the form and format of the file is simple. the <Root> might be whatever root name. <AUTHOR> and <POST> representes table names and <AUT_ID>, <AUT_FIRSTNAME> ... representes the columns
if you want more than one entry, simply duplicate the nodes. see <POST>


to test this file simply do the following:

```c#
      // create the test file
      string fileName = this.GetType().AssemblyDirectory() + "\\input\\test1_in.xml";
      
      //create the loader 
      IDataLoader loader = new CachingDataLoader(new XmlDataLoader(fileName));

      // use the context like you would do with effort using our specific loader
      using (SampleContext ctx = new SampleContext(DbConnectionFactory.CreateTransient(loader)))
      {
          ctx.Authors.ToList().Count.ShouldBe(3);
          ctx.Authors.Where(a => a.Experience > 100).Count().ShouldBe(2);
      }
```           
            

That's it. Now you can extract some data using Access or other tool (we provide some method to extract entities from a database and write it to xml files) that can save data as xml copy the content you want to test in a file and there you go...
