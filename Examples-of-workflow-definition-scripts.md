This page contains a set of workflow definition scripts that you can use to build your next workflow pipeline.

## Simple workflow for doing an HTTP request

This workflow will perform a GET request to URL: `https://aventurata.ro/wp-json/wp/v2`, will assert response status code to be 200 OK and will save the output returned by the request into a variable named `requestBody`. This variable will be printed and visible for users.

```json
{
  "commands": [
    {
      "@type": "httpRequest",
      "name": "Make HTTP request",
      "inputs": [
        {
          "name": "httpRequest.url",
          "value": "https://aventurata.ro/wp-json/wp/v2"
        }
      ],
      "asserts": [
        {
          "name": "Assert request status code",
          "value": "output.getStatusCode() == org.springframework.http.HttpStatus.OK",
          "@type": "java"
        }
      ],
      "outputs": [
        {
          "name": "requestBody",
          "value": "output.getBody()",
          "@type": "java"
        }
      ]
    },
    {
      "@type": "print",
      "name": "Print requestBody",
      "inputs": [
        {
          "name": "print.keys",
          "value": [
            "requestBody"
          ]
        }
      ]
    }
  ]
}
```

Details about implementation:
* 2 commands are used: `httpRequest` + `print`.
* we are playing with `inputs`, `asserts` and `outputs`.
* as runtime evaluator, we are using Java compiler.

## Simple workflow for integrating external library

This workflow will integrate [JsonPath](https://github.com/json-path/JsonPath) library to extend Java command functionality.
The library is loaded as an external JAR when application is starting, during bootstrap phase.

For being able to run this workflow, please load the following external JARs:
```yml
my-workflows:
  config:
    loader:
      jars:
        - accessors-smart-2.5.0.jar
        - json-smart-2.5.0.jar
        - json-path-2.9.0.jar
```

Once this is done and application is restarted, please run the workflow:
```json
{
  "commands": [
    {
      "name": "Parse JSON using JsonPath library",
      "@type": "java",
      "inputs": [
        {
          "name": "java.scriptLines",
          "value": [
            "import com.jayway.jsonpath.JsonPath;",
            "import org.myworkflows.domain.WorkflowRunCache;",
            "public class DynamicClass {",
            "  public Object run(WorkflowRunCache cache) {",
            "    return JsonPath.parse(\"[{'a':1,'b':2}]\").read(\"$[0]['b']\");",
            "  }",
            "}"
          ]
        }
      ],
      "outputs": [
        {
          "name": "test",
          "value": "output",
          "@type": "java"
        }
      ]
    },
    {
      "@type": "print",
      "name": "Print test value",
      "inputs": [
        {
          "name": "print.keys",
          "value": [
            "test"
          ]
        }
      ]
    }
  ]
}
```

Details about implementation:
* 2 commands are used: `java` + `print`.
* we are playing with `inputs` and `outputs`.
* as runtime evaluator, we are using Java compiler.