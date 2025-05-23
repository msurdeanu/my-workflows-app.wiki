This page contains a set of workflow definition samples that you can use to build your next workflow pipeline. :)

## Simple workflow for performing an HTTP request

This workflow will perform a GET request to URL `https://aventurata.ro/wp-json/wp/v2`, will assert that response status code is 200 OK and will save the output returned by the request into a variable named `requestBody`. This variable will be printed and visible for end users.

```json
{
  "commands" : [ {
    "@type" : "httpRequest",
    "name" : "Make HTTP request",
    "inputs" : [ {
      "name" : "httpRequest.url",
      "value" : "https://aventurata.ro/wp-json/wp/v2"
    } ],
    "asserts" : [ {
      "name" : "Assert request status code",
      "value" : "output.getStatusCode() == org.springframework.http.HttpStatus.OK",
      "@type" : "java"
    } ],
    "outputs" : [ {
      "name" : "requestBody",
      "value" : "output.getBody()",
      "@type" : "java"
    } ]
  }, {
    "@type" : "print",
    "name" : "Print requestBody",
    "inputs" : [ {
      "name" : "print.keys",
      "value" : [ "requestBody" ]
    } ]
  } ]
}
```

Details about implementation:
* 2 commands are used: `httpRequest` + `print`.
* we are playing with `inputs`, `asserts` and `outputs`.
* as runtime evaluator, we are using Java compiler.

## Simple workflow for integrating an external library

This workflow will integrate [JsonPath](https://github.com/json-path/JsonPath) library to extend Java functionality.
The library is loaded as an external JAR when application is starting, during bootstrap phase.

For being able to run this workflow, please load the following external JARs from application config:
```yml
my-workflows:
  config:
    loader:
      jars:
        - accessors-smart-2.5.0.jar
        - json-smart-2.5.0.jar
        - json-path-2.9.0.jar
```

Once application config is changed and application is restarted, please run the following workflow:
```json
{
  "commands" : [ {
    "name" : "Parse JSON using JsonPath library",
    "@type" : "java",
    "inputs" : [ {
      "name" : "java.scriptLines",
      "value" : [ "import com.jayway.jsonpath.JsonPath;", "import org.myworkflows.domain.WorkflowRunCache;", "public class DynamicClass {", "  public Object run(WorkflowRunCache cache) {", "    return JsonPath.parse(\"[{'a':1,'b':2}]\").read(\"$[0]['b']\");", "  }", "}" ]
    } ],
    "outputs" : [ {
      "name" : "test",
      "value" : "output",
      "@type" : "java"
    } ]
  }, {
    "@type" : "print",
    "name" : "Print test value",
    "inputs" : [ {
      "name" : "print.keys",
      "value" : [ "test" ]
    } ]
  } ]
}
```

Details about implementation:
* 2 commands are used: `java` + `print`.
* we are playing with `inputs` and `outputs`.
* as runtime evaluator, we are still using Java compiler.

### How to process outputs using JsonPath library?

Using `java` as runtime evaluator:
```json
{
  "commands" : [ {
    "@type" : "httpRequest",
    "name" : "Make HTTP request",
    "inputs" : [ {
      "name" : "httpRequest.url",
      "value" : "https://aventurata.ro/wp-json/wp/v2"
    } ],
    "asserts" : [ {
      "name" : "Assert request status code",
      "value" : "output.getStatusCode() == org.springframework.http.HttpStatus.OK",
      "@type" : "java"
    } ],
    "outputs" : [ {
      "name" : "namespace",
      "value" : "com.jayway.jsonpath.JsonPath.parse((String) output.getBody()).read(\"$.namespace\")",
      "@type" : "java"
    } ]
  }, {
    "@type" : "print",
    "name" : "Print 'namespace'",
    "inputs" : [ {
      "name" : "print.keys",
      "value" : [ "namespace" ]
    } ]
  } ]
}
```

Using `spel` as runtime evaluator:
```json
{
  "commands" : [ {
    "@type" : "httpRequest",
    "name" : "Make HTTP request",
    "inputs" : [ {
      "name" : "httpRequest.url",
      "value" : "https://aventurata.ro/wp-json/wp/v2"
    } ],
    "asserts" : [ {
      "name" : "Assert request status code",
      "value" : "#output.getStatusCode() == T(org.springframework.http.HttpStatus).OK",
      "@type" : "spel"
    } ],
    "outputs" : [ {
      "name" : "namespace",
      "value" : "T(com.jayway.jsonpath.JsonPath).parse(#output.getBody()).read('$.namespace')",
      "@type" : "spel"
    } ]
  }, {
    "@type" : "print",
    "name" : "Print 'namespace'",
    "inputs" : [ {
      "name" : "print.keys",
      "value" : [ "namespace" ]
    } ]
  } ]
}
```

Using `groovy` as runtime evaluator:
```json
{
  "commands" : [ {
    "@type" : "httpRequest",
    "name" : "Make HTTP request",
    "inputs" : [ {
      "name" : "httpRequest.url",
      "value" : "https://aventurata.ro/wp-json/wp/v2"
    } ],
    "asserts" : [ {
      "name" : "Assert request status code",
      "value" : "output.getStatusCode() == org.springframework.http.HttpStatus.OK",
      "@type" : "groovy"
    } ],
    "outputs" : [ {
      "name" : "namespace",
      "value" : "com.jayway.jsonpath.JsonPath.parse(output.getBody()).read('$.namespace')",
      "@type" : "groovy"
    } ]
  }, {
    "@type" : "print",
    "name" : "Print 'namespace'",
    "inputs" : [ {
      "name" : "print.keys",
      "value" : [ "namespace" ]
    } ]
  } ]
}
```

## Simple loop command with sleep inside

This workflow defines a list of 3 integers = `List.of(1000, 2000, 3000)` and submits this list to a `loop` command which will iterate over each element and will call a `sleep` command which will sleep exactly the time provided (in milliseconds). Workflow total run time will be around 6 seconds.

The workflows show an interesting approach when output is present inside the subcommand, since the type of this variable is a `Map`.

```json
{
  "commands" : [ {
    "@type" : "nothing",
    "name" : "Inject a list with 3 integer values",
    "inputs" : [ {
      "name" : "items",
      "value" : [ 1000, 2000, 3000 ]
    } ]
  }, {
    "@type" : "loop",
    "name" : "Loop over the items and sleep accordingly",
    "inputs" : [ {
      "name" : "loop.items",
      "value" : [ 1000, 2000, 3000 ]
    }, {
      "name" : "loop.backoffPeriod",
      "value" : 1000
    } ],
    "subcommands" : [ {
      "@type" : "sleep",
      "name" : "Sleep a while",
      "inputs" : [ {
        "name" : "sleep.time",
        "value" : "$(loop.item)",
        "@type" : "groovy"
      } ],
      "outputs" : [ {
        "name" : "executionTime",
        "value" : "output",
        "@type" : "groovy"
      } ]
    } ]
  }, {
    "@type" : "print",
    "name" : "Print executionTime",
    "inputs" : [ {
      "name" : "print.keys",
      "value" : [ "executionTime" ]
    } ]
  } ]
}
```

Details about implementation:
* 4 different commands are used: `nothing` + `loop` (with subcommand `sleep`) + `print`.
* we are playing with cache access pattern feature to access current loop item from workflow local cache: `$(loop.item)`
* Groovy is used as runtime evaluator.

## Simple workflow with `finally` command

```json
{
  "commands" : [ {
    "@type" : "sleep",
    "name" : "Sleep without time"
  } ],
  "finallyCommands" : [ { 
    "@type" : "sleep",
    "name" : "Finally command",
    "inputs" : [
      {
        "name": "sleep.time",
        "value": 3000
      }]
  } ]
}
```

Details about implementation:
* finally commands are run even if there is an exception.
* finally commands will not affect the status of the entire workflow.