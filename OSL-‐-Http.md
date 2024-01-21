# Commands

## new

`http "new"`

resets the current http data

## method

`http "method" "get"`

sets the currently used http method

## type

`http "type" "text/plain"`

sets the currently used request type

## body

`http "body" "content goes here"`
sets the body content for the request

## sendto

`http "sendto" "url"`

sends the request to a url

## get_response

`http "get_response"`

grabs the response from the website, and sets the variable called "response" to the response value

(will be null when you have no response)

check for a response like this:
```
http "get_response"

if response != null (
  // my code to run if i have a response
)
```