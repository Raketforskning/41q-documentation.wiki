# 41Q API documentation
This document describes how the API for the 41Q Personality Test website can be accessed and used.

## 1. Access

Access is currently manually granted by the 41Q team. The Client ID and Client Secret will manually be sent to you.

There are currently no hard limits for requests, but soft limits may apply.

## 2. General request information

### 2.1 Base URL

All endpoints can be reached through `HTTP POST` at the base URL: `https://api.41q.com`, with the API version number specified as first part of the URI. E.g.: `https://api.41q.com/v1`

### 2.2 Input format

All URLs should end with the input format (`json`, `xml` or `html`). E.g.: `https://api.41q.com/v1/questions.json` (_please note that `json` is the only supported format at the moment_).

### 2.3 Base parameters
All requests should include the following parameters:

Parameter | Data type | Description | Data
----------|-----------|-------------|---------
`client_id` | `string` | a unique client ID | 
`client_secret` | `string` | a unique and private secret key | 
`lang` | `string` | preferred language of response | ISO 3166-1 alpha-2, e.g. `en`
`response_format` | `string` | preferred format of the response | `json`, `xml` or `html`. _Please note that `json` is the only supported format at the moment_

All parameters are required.

## 3. Endpoints 

### 3.1 /questions

Gets all questions.

**Parameters**

Parameter | Data type | Description | Data
----------|-----------|-------------|---------
`count` | `int` | the question count to be retrieved | `20` or `41`
`response_parts` | `string` | preferred returned information | `question`, `answer`, `help_head`, `help_text`. Combined with a plus (e.g. `question+answer+help_text`)

**Request sample**

```JSON
POST /v1/questions.json HTTP/1.1
Host: api.41q.com
{
  "client_id": "ACLIENTID", 
  "client_secret": "d41d8cd98f00b204e9800998ecf8427e", 
  "lang": "se", 
  "response_format": "json", 
  "response_parts": "question+answer+help_head+help_text",
  "count": 20
}
```

**Response sample**

```JSON
{
    "1": {
        "no": 1,
        "question": "At a party, do you",
        "answers": {
            "1": {
                "no": 1,
                "answer": "interact with many, including strangers",
                "help": {
                    "head": "Interact with many, including strangers",
                    "text": "You become a social butterfly and socialize with as many people as you can."
                }
            },
            "2": {
                "no": 2,
                "answer": "interact with a few, known to you",
                "help": {
                    "head": "Interact with a few, known to you",
                    "text": "You choose to mingle only with those people at the party whom you already know and feel comfortable with."
                }
            }
        }
    },
    ..
}
```

### 3.2 /result

Gets the result from a test.

**Parameters**

Parameter | Data type | Description | Data
----------|-----------|-------------|---------
`q1` | `int` | question 1 response | `1` or `2`
`q2` | `int` | question 2 response | `1` or `2`
`q..` | `int` | question .. response | `1` or `2` 
`response_parts` | `string` | preferred returned information | `profile_code`, `title`, `description`, `jobs`, `famous_people`. Combined with a plus (e.g. `profile_code+title+description`)

**Request sample**

```JSON
POST /v1/result.json HTTP/1.1
Host: api.41q.com
{
  "client_id": "ACLIENTID", 
  "client_secret": "d41d8cd98f00b204e9800998ecf8427e", 
  "lang": "se", 
  "response_format": "json", 
  "response_parts": "profile_code+title+description+jobs+famous_people",
  "q1": 2,
  "q2": 1,
  "q3": 1,
  ..
  "q18": 1,
  "q19": 2,
  "q20": 2
}
```

**Response sample**

```JSON
{
    "profile_code": "12345678",
    "title": "Harmony-seeking Idealist",
    "description": "Quietly forceful, original and sensitive. [More text]. Likely to be individualistic, rather than leading or following.",
    "jobs": "Counselors, [more jobs], social workers.",
    "famous_people": [
        {"name": "Adam Sandler", "occupation": "actor and comedian"},
        {"name": "Gillian Anderson", "occupation": "actress"},
        ..
        {"name": "Johann Wolfgang von Goethe", "occupation": "poet"}
    ]
}
```

### 3.3 /match
TBD

### 3.4 /request-count
TBD

## 4 Errors
This is a list of the currently implemented error codes. You will get a response (with HTTP status code `400`) that looks similar to this:

```JSON
{
    "error": true,
    "code": 100,
    "text": "No client_id and client_secret match"
}
```

Code | Error | Explanation
-----|-------|------------
100 | No client_id and client_secret match | You supplied a client_id and a client_secret that is not registered at our end.
210 | No client_id supplied | 
220 | No client_secret supplied | 
230 | No lang supplied | 
231 | The supplied lang value is not supported | 
240 | No response_format supplied | 
241 | The supplied response_format value is not supported | 