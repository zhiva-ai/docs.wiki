1. Open a version of the docs you want to add code to.
2. Select path. "Path" means the whole path to an API call. Sth. like `paths -> /user -> post`
3. If there is no `x-codeSamples` property in this path create one like:
```yaml
paths:
  /pet:
    post:
      [...other yaml attributes]
      x-codeSamples:
        - lang: 'C#'
          source: |
            if (response.statusCode == HttpStatusCode.Created)
            {
              // Successfully created
            }
```
4. Done

### Additional info

#### Languages

List of supported languages that can be put into `lang` attribute:
`js`, `json`, `c++`, `cpp`, `c#`, `objectivec`, `schell`, `bash`, `python`, `java`, `r`, `go`.

##### Multiple examples from the same language

If you want to create more than one example from the same language you want to name them. To do that please use the `name` attribute like this:
```yaml
      x-codeSamples:
        - lang: 'C#'
          name: 'v > 8'
          source: |
            using System;

            Console.WriteLine("Hello, world!");
        - lang: 'C#'
          name: 'v <= 8'
          source: |
            using System;
            
            // A version of the classic "Hello World" program
            class Program
            {
                static void Main(string[] args)
                {
                    Console.WriteLine("Hello, world!");
                }
            }
```
This will display two `C#` code samples one with the name `v > 8 <C#>` and the second with the name `v <= 8 <C#>`.