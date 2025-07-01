This page contains a set of workflow definition samples that you can use to build your next workflow pipeline. :)

## Simple workflow for performing an HTTP request

This workflow will perform a GET request to URL `https://aventurata.ro/wp-json/wp/v2`, will assert that response status code is 200 OK and will save the output returned by the request into a variable named `requestBody`. This variable will be printed and visible for end users.

```yaml
# Simple HTTP request workflow
commands:
- name: Make HTTP request
  class: httpRequest
  inputs:
  - name: httpRequest.url
    value: https://aventurata.ro/wp-json/wp/v2
  asserts:
  - name: Check status code
    class: java
    value: output.getStatusCode() == org.springframework.http.HttpStatus.OK
  outputs:
  - name: requestBody
    class: java
    value: output.getBody()
- name: Print 'requestBody' variable
  class: print
  inputs:
  - name: print.keys
    value:
    - requestBody
```

Details about implementation:
* 2 commands are used: `httpRequest` + `print`.
* we are playing with `inputs`, `asserts` and `outputs`.
* as runtime evaluator, we are using Java compiler.

## Simple workflow for integrating an external library

This workflow will integrate [JsonPath](https://github.com/json-path/JsonPath) library to extend Java functionality.
The library is loaded as an external JAR when application is starting, during bootstrap phase.

For being able to run this workflow, please upload the following external JARs to the `libs` folder and set application properties:
```yaml
my-workflows:
  config:
    library:
      base-directory: "./libs"
# accessors-smart-2.5.0.jar
# json-smart-2.5.0.jar
# json-path-2.9.0.jar
```

Once application config is changed and application is restarted, please run the following workflow:
```yaml
commands:
- name: Parse JSON using JsonPath library
  class: java
  inputs:
  - name: java.script
    value: |
      import com.jayway.jsonpath.JsonPath;
      import org.myworkflows.domain.WorkflowRunCache;
      public class DynamicClass {
        public Object run(WorkflowRunCache cache) {
          return JsonPath.parse("[{'a':1,'b':2}]").read("$[0]['b']");
        }
      }
  outputs:
  - name: test
    class: java
    value: output
- name: Print 'test' variable
  class: print
  inputs:
  - name: print.keys
    value:
    - test
```

Details about implementation:
* 2 commands are used: `java` + `print`.
* we are playing with `inputs` and `outputs`.
* as runtime evaluator, we are still using Java compiler.

### How to process outputs using JsonPath library?

Using `java` as runtime evaluator:
```yaml
commands:
- name: Make HTTP request
  class: httpRequest
  inputs:
  - name: httpRequest.url
    value: https://aventurata.ro/wp-json/wp/v2
  asserts:
  - name: Check status code
    class: java
    value: output.getStatusCode() == org.springframework.http.HttpStatus.OK
  outputs:
  - name: namespace
    class: java
    value: "com.jayway.jsonpath.JsonPath.parse((String) output.getBody()).read(\"$.namespace\")"
- name: Print 'namespace' variable
  class: print
  inputs:
  - name: print.keys
    value:
    - namespace
```

Using `spel` as runtime evaluator:
```yaml
commands:
- name: Make HTTP request
  class: httpRequest
  inputs:
  - name: httpRequest.url
    value: https://aventurata.ro/wp-json/wp/v2
  asserts:
  - name: Check status code
    class: spel
    value: "#output.getStatusCode() == T(org.springframework.http.HttpStatus).OK"
  outputs:
  - name: namespace
    class: spel
    value: "T(com.jayway.jsonpath.JsonPath).parse(#output.getBody()).read('$.namespace')"
- name: Print 'namespace' variable
  class: print
  inputs:
  - name: print.keys
    value:
    - namespace
```

Using `groovy` as runtime evaluator:
```yaml
commands:
- name: Make HTTP request
  class: httpRequest
  inputs:
  - name: httpRequest.url
    value: https://aventurata.ro/wp-json/wp/v2
  asserts:
  - name: Check status code
    class: groovy
    value: "output.getStatusCode() == org.springframework.http.HttpStatus.OK"
  outputs:
  - name: namespace
    class: groovy
    value: "com.jayway.jsonpath.JsonPath.parse(output.getBody()).read('$.namespace')"
- name: Print 'namespace' variable
  class: print
  inputs:
  - name: print.keys
    value:
    - namespace
```

## Simple loop command with sleep inside

This workflow defines a list of 3 integers = `List.of(1000, 2000, 3000)` and submits this list to a `loop` command which will iterate over each element and will call a `sleep` command which will sleep exactly the time provided (in milliseconds). Workflow total run time will be around 6 seconds.

The workflows show an interesting approach when output is present inside the subcommand, since the type of this variable is a `Map`.

```yaml
commands:
- name: Loop over 3 items and sleep accordingly for each of them
  class: loop
  inputs:
  - name: loop.items
    value:
    - 1000
    - 2000
    - 3000
  - name: loop.backoffPeriod
    value: 1000
  subcommands:
  - name: Sleep a while
    class: sleep
    inputs:
    - name: sleep.time
      class: groovy
      value: $(loop.item)
    outputs:
    - name: executionTime
      class: groovy
      value: output
- name: Print 'executionTime' variable
  class: print
  inputs:
  - name: print.keys
    value:
    - executionTime
```

Details about implementation:
* 3 different commands are used: `loop` (with subcommand `sleep`) + `print`.
* we are playing with cache access pattern feature to access current loop item from workflow local cache: `$(loop.item)`
* Groovy is used as runtime evaluator.

## Simple workflow with `finally` command

```yaml
commands:
- name: Sleep without any time
  class: sleep
  #inputs:
  #- name: sleep.time
  #  value: 0
finallyCommands:
- name: This command executes even if there is an exception reported
  class: sleep
  inputs:
  - name: sleep.time
    value: 3000
```

Details about implementation:
* finally commands are run even if there is an exception.
* finally commands will not affect the status of the entire workflow. In our case, the workflow will fail because `sleep.time` is undefined for the first command, but it will fail after 3 seconds.

## Simple workflow with `ifs` condition

```yaml
commands:
- name: Generate random number
  class: nothing # Java command can be also used to generate the random number
  inputs:
  - name: random.number
    class: groovy
    value: new java.util.Random().nextInt(100)
- name: Print 'random.number' variable only if we deal with an even number
  class: print
  ifs:
  - name: Check if even number # if the number is odd the command will be skipped
    class: groovy
    value: $(random.number) % 2 == 0
  inputs:
  - name: print.keys
    value:
    - random.number
```

Details about implementation:
* 2 different commands are used: `nothing` + `print`.
* 1st command is responsible for generating a random number between 0 and 99 (included).
* 2nd command will run only if the number generated at step 1 is even. This second command is responsible for printing the number.
* Groovy is used as runtime evaluator.