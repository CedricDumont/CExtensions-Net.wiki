### Dump Db Context as xml

to dump a DBContext as xml, you just need a reference to a DBContext and issue µ
the following:

  ```c#    
  
    await ctx.AsXmlAsync("CExtensions.Effort.SampleApp", ContextDataEnum.Local); 
      
  ```
  
where 
- ContextDataEnum.Local will dump only the data contained in the local context
(i.e : the data you have fetched and acted on locally)

- ContextDataEnum.All will load all your database. except if you pass an Entity
 name and an it's Id.


