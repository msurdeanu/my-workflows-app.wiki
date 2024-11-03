# Examples of workflow definition scripts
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