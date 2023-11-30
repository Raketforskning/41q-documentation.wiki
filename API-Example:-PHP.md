### Questions
The following code can be used to quickly get started with the questions

```PHP
<?php

$url = 'https://www.41q.com/v1/';

// Setup questions
$config = new stdClass;
$config->client_id = '<your client id>';
$config->client_secret = '<your client secret>';

$config->lang = 'en';
$config->response_format = 'json';

// For questions
$config->count = 20;
$config->response_parts = 'question+answer+help_head+help_text';
$url.= 'questions.json';

// Open connection
$ch = curl_init();

// Set the url, number of POST vars, POST data
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_POST, count($config));
curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($config));
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);
curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, false);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

// Execute post
$result = json_decode(curl_exec($ch));
$code = (int)curl_getinfo($ch, CURLINFO_HTTP_CODE);

// If successful
if ($code == 200) {

	$i = 1;

	// Loop through the questions
	while ($i <= 20) {
		$question = $result->$i;
		$answer1 = '1';
		$answer2 = '2';

		echo '<div>';
		echo '<p><b>' . 'Question #' . $question->no . ': ' . $question->question . '</b></p>';
		echo '<p>' . $question->answers->$answer1->answer . '</p>';
		echo '<p>' . $question->answers->$answer2->answer . '</p>';
		echo '</div>';

		++$i;
	}

}
```