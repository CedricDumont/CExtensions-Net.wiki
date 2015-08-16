This page describes how to test a project (A service method) using xml files as input and an expected output.

you can also check the following sample project [SampleApp.Test project](https://github.com/CedricDumont/CExtensions-Net/tree/master/src/CExtensions.Effort.SampleApp.Test)
that uses xml input and expected data to test a service.

### here are the required steps

1. First step is to create a test project using the test project of your choice.
(I use XUnit)

2. inside this test project create a folder and call it *input* this is not
a requirement, but it's the default name

3. inside this folder you can place some xml file that represent the state of the 
database before the service is called. the following conventions applies:

      *[testName]_in.xml*  for the input data to load before the service is called
      *[testName]_out.xml*   representing the expected state of the database after the service is called 

      where [testName] is an arbitrary testname (ie : test1, test-deleting-post...)
      *files must have their properties set to Build Action : Content and Copy Always*

4. if you followed this convention, here is how you get the input context:

      ```c#
      SampleContext ctx = 
         new XmlFileContext<SampleContext>(
            this.GetType()).InputContext(testname);
      ```

5. and here is how you get the expected context

      ```c#
      SampleContext ctx = 
         new XmlFileContext<SampleContext>(
            this.GetType()).ExpectedContext(testname);
      ```

6. and here is how you comare the context

      ```c#
        var result = await inputCTX.CompareTo(_expectedCTX, _modelNamespace);  
        // _modelNamespace is the namespace of the model and the context.
        // here : "CExtensions.Effort.SampleApp"
      ```
      
7. here a test method:

```c#
        [Fact]
        public async Task ShouldDeletePost()
        {
            using (SampleContext ctx = GetInputContext("test1"))
            {
                using (Service svc = new Service(ctx))
                {
                    svc.DeletPostWithId(1);

                    var result  = await ctx.CompareTo(GetExpectedContext("test1"), 
                                         _modelNamespace);

                    result.AreEqual.ShouldBe(true, result.ToString());
                }
            }
        }
```         

### here are some xml samples

example of xml content : you could have this as input

```xml
<Root>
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

and if your method should delete a post by it's id (example id : 2), then the expected output would be:

```xml
<Root>
  <POST>
    <Post_Id>1</Post_Id>
    <Subject>First Text</Subject>
    <Body>Some Text here</Body>
    <AUT_ID>1</AUT_ID>
  </POST>  
</Root>
```

and the test should pass...
 
 

