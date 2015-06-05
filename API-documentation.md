# 41Q API documentation
This document describes how the API for the 41Q Personality Test website can be accessed and used.

## 1. Access

Access is currently manually granted by the 41Q team. The Client ID and Client Secret and Client Public Key will manually be sent to you.

Individual hard request limits are applied per account.

## 2. General request information

### 2.1 Base URL

All endpoints can be reached through `HTTP POST` at the base URL: `https://api.41q.com`, with the API version number specified as first part of the URI. E.g.: `https://api.41q.com/v1`

### 2.2 Input format

All URLs should end with the input format (`json`, `xml` or `html`). E.g.: `https://api.41q.com/v1/questions.json` (_please note that `json` and `xml` is the only supported format at the moment_).

### 2.3 Base parameters
All requests should include the following parameters:*

Parameter | Data type | Description | Data
----------|-----------|-------------|---------
`client_id` | `string` | a unique client ID | 
`client_secret` | `string` | a private secret key | *
`client_public_key` | `string` | a public key | *
`lang` | `string` | preferred language of response | ISO 3166-1 alpha-2, e.g. `en` or `se`. _Please note that `en` is the only supported language at the moment_
`response_format` | `string` | preferred format of the response | `json`, `xml` or `html`. _Please note that `json` and `xml` is the only supported format at the moment_

All parameters are required except for `client_secret` and `client_public_key`.*

*&nbsp;`client_secret` should only be used in backend code where only you have access to the secret. `client_public_key` can be used on either backend or frontend, but its intented use is for frontend code where users can find it (e.g. when using the Javascript SDK). Only one of them should be specified when making requests.

## 3. Endpoints 

### 3.1 /questions

Gets all questions.

**Parameters**

Parameter | Data type | Description | Data
----------|-----------|-------------|---------
`count` | `int` | the question count to be retrieved | `20` or `41`
`response_parts` | `string` | preferred returned information | `question`, `answer`, `help_head`, `help_text`. Combined with a plus (e.g. `question+answer+help_text`)

**Request sample**

JSON:
```JSON
POST https://api.41q.com/v1/questions.json
{
  "client_id": "YOURCLIENTID", 
  "client_secret": "d41d8cd98f00b204e9800998ecf8427e", 
  "lang": "en", 
  "response_format": "json", 
  "response_parts": "question+answer+help_head+help_text",
  "count": 20
}
```

XML:
```XML
POST https://api.41q.com/v1/questions.xml
<?xml version='1.0' standalone='yes'?>
<request>
  <client_id>YOURCLIENTID</client_id>
  <client_secret>d41d8cd98f00b204e9800998ecf8427e</client_secret>
  <lang>en</lang>
  <response_format>xml</response_format>
  <response_parts>question+answer+help_head+help_text</response_parts>
  <count>20</count>
</request>
```

**Response sample**

JSON:
```JSON
{
    "1": {
        "no": 1,
        "question": "At a party, do you", // question
        "answers": { // answer
            "1": {
                "no": 1,
                "answer": "interact with many, including strangers",
                "help": {
                    "head": "Interact with many, including strangers", // help_head
                    "text": "You become a social butterfly and socialize with as many people as you can." // help_text
                }
            },
            "2": {
                "no": 2,
                "answer": "interact with a few, known to you",
                "help": {
                    "head": "Interact with a few, known to you", // help_head
                    "text": "You choose to mingle only with those people at the party whom you already know and feel comfortable with." // help_text
                }
            }
        }
    },
    ..
}
```

XML:
```XML
<?xml version="1.0" encoding="utf-8"?>
<questions>
    <question>
        <no>1</no>
        <question>At a party, do you</question>
        <answers>
            <answer>
                <no>1</no>
                <answer>interact with many, including strangers</answer>
                <help>
                    <head>Interact with many, including strangers</head>
                    <text>You become a social butterfly and socialize with as many people as you can.</text>
                </help>
            </answer>
            <answer>
                <no>2</no>
                <answer>interact with a few, known to you</answer>
                <help>
                    <head>Interact with a few, known to you</head>
                    <text>You choose to mingle only with those people at the party whom you already know and feel comfortable with.</text>
                </help>
            </answer>
        </answers>
    </question>
    <question>
        <no>2</no>
        <question>Are you more impressed by</question>
        <answers>
            <answer>
                <no>1</no>
                <answer>principles</answer>
                <help>
                    <head>Principles</head>
                    <text>You tend to give more weight to reason and logic.</text>
                </help>
            </answer>
            <answer>
                <no>2</no>
                <answer>emotions</answer>
                <help>
                    <head>Emotions</head>
                    <text>You tend to be more fascinated by feelings and passions.</text>
                </help>
            </answer>
        </answers>
    </question>
    ..
</questions>
```

### 3.2 /result

Gets the result from a test.

**Parameters**

Parameter | Data type | Description | Data
----------|-----------|-------------|---------
`q1` | `int` | question 1 response | `1` or `2`
`q2` | `int` | question 2 response | `1` or `2`
`q..` | `int` | question .. response | `1` or `2` 
`response_parts` | `string` | preferred returned information | `title`, `description`, `jobs`, `famous_people`, `bars`. Combined with a plus (e.g. `title+description+bars`)

**Request sample**

JSON:
```JSON
POST https://api.41q.com/v1/result.json
{
  "client_id": "YOURCLIENTID", 
  "client_secret": "d41d8cd98f00b204e9800998ecf8427e", 
  "lang": "en", 
  "response_format": "json", 
  "response_parts": "title+description+jobs+famous_people",
  "q1": 2,
  "q2": 1,
  "q3": 1,
  ..
  "q18": 1,
  "q19": 2,
  "q20": 2
}
```

XML:
```XML
POST https://api.41q.com/v1/result.xml
<?xml version='1.0' standalone='yes'?>
<request>
  <client_id>YOURCLIENTID</client_id>
  <client_secret>d41d8cd98f00b204e9800998ecf8427e</client_secret>
  <lang>en</lang>
  <response_format>xml</response_format>
  <response_parts>title+description+jobs+famous_people</response_parts>
  <q1>2</q1>
  <q2>1</q2>
  <q3>1</q3>
  ..
  <q18>1</q18>
  <q19>2</q19>
  <q20>2</q20>
</request>
```

**Response sample**

JSON:
```JSON
{
    "title": "Harmony-seeking Idealist", // title
    "description": "Quietly forceful, original and sensitive. [More text]. Likely to be individualistic, rather than leading or following.", // description
    "jobs": "Counselors, [more jobs], social workers.", // jobs
    "famous_people": [ // famous_people
        {"name": "Adam Sandler", "occupation": "actor and comedian"},
        {"name": "Gillian Anderson", "occupation": "actress"},
        ..
        {"name": "Johann Wolfgang von Goethe", "occupation": "poet"}
    ],
    "introvert": 3, // bars
    "intuitive": 2, // bars
    "feeling": 2, // bars
    "perceiving": 5, // bars
    "extrovert": 6, // bars
    "sensing": 7, // bars
    "thinking": 7, // bars
    "judging": 4 // bars
}
```

XML:
```XML
<?xml version="1.0" encoding="utf-8"?>
<result>
    <title>Harmony-seeking Idealist</title>
    <description>Quietly forceful, original and sensitive. [More text]. Likely to be individualistic, rather than leading or following.</description>
    <jobs>Counselors, [more jobs], social workers.</jobs>
    <famous_people>
        <person>
            <name>Adam Sandler</name>
            <occupation>actor and comedian</occupation>
        </person>
        <person>
            <name>Gillian Anderson</name>
            <occupation>actress</occupation>
        </person>
        ..
        <person>
            <name>Johann Wolfgang von Goethe</name>
            <occupation>poet</occupation>
        </person>
    </famous_people>
    <introvert>3</introvert>
    <intuitive>2</intuitive>
    <feeling>2</feeling>
    <perceiving>5</perceiving>
    <extrovert>6</extrovert>
    <sensing>7</sensing>
    <thinking>7</thinking>
    <judging>4</judging>
</result>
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
    "code": 101,
    "text": "No client_id and client_secret/client_public_key match"
}
```

_The endpoint `/result` may have an `answers` property which contains a code that can be saved by the user for a future request._

Code | Error | Explanation
-----|-------|------------
101 | No client_id and client_secret/client_public_key match | You supplied a client_id and a client_secret/client_public_key that is not registered at our end.
200 | No input format supplied | 
201 | The supplied input format is not supported | 
210 | No client_id supplied | 
221 | No client_secret or client_public_key supplied | 
225 | No origin specified | 
226 | No origin match | 
230 | No lang supplied | 
231 | The supplied lang value is not supported | 
240 | No response_format supplied | 
241 | The supplied response_format value is not supported | 
250 | No action supplied | 
251 | The supplied action is not supported | 
260 | Limit of X requests every Y has been reached. Next request can be made in Z seconds | 
404 | This URL does not exist | The requested URL does not exist.
405 | This method is not supported | The request method is not supported. Only POST requests are supported
511 | No response_parts | 
521 | No question count | 
522 | The supplied count value is not supported | 
601-641 | Question answer is empty | Note that our check currently only goes up to question 20
642-682 | Supplied answer for question is not correct | Note that our check currently only goes up to question 20