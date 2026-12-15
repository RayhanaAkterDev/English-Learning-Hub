---
description: Learn English, one concept at a time.
icon: house
coverY: -56.79087267872315
layout:
  width: wide
  cover:
    visible: true
    size: full
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
  outline:
    visible: false
  pagination:
    visible: false
  metadata:
    visible: false
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: false
---

# English Learning Hub

{% columns %}
{% column %}
## Welcome to **English Learning Hub**&#x20;

#### — _your personal space to learn, practice, and improve your English._

> Whether you're learning English from the beginning or improving your existing skills, this hub provides the resources you need to learn step by step.
>
>
>
> Explore easy-to-understand grammar lessons, useful vocabulary, everyday expressions, and IELTS resources—all in one place. Learn at your own pace with practical examples and simple explanations to build your confidence and improve your English.



<a href="http://app.gitbook.com/grammar" class="button primary">Explore Grammar</a><a href="http://app.gitbook.com/ielts" class="button secondary">IELTS Programs</a>
{% endcolumn %}

{% column %}
<div data-with-frame="true"><figure><img src=".gitbook/assets/Screenshot_1.png" alt=""><figcaption></figcaption></figure></div>
{% endcolumn %}
{% endcolumns %}



***



<h3 align="center">Explore Learning Areas</h3>

<p align="center">Choose a topic to start your learning journey.</p>

<button type="button" class="button primary" data-action="search" data-scope="space" data-icon="magnifying-glass">Search areas...</button>&#x20;



<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td>📘</td><td><strong>Grammar</strong></td><td>Understand grammar rules<br>and sentence structures.</td><td><a href="https://app.gitbook.com/o/nzDwy2xPI0Jvaf87bK7r/s/vmRG1n0NCvZQL0rZHN2t/">Grammar</a></td><td><a href=".gitbook/assets/no-code.jpg">no-code.jpg</a></td></tr><tr><td><h4>🔤</h4></td><td><strong>Vocabulary &#x26; Expressions</strong></td><td>Learn useful words, meanings, examples, and everyday expressions.</td><td><a href="https://app.gitbook.com/s/vmRG1n0NCvZQL0rZHN2t/getting-started/your-first-project">Your first project</a></td><td><a href=".gitbook/assets/hosted.jpg">hosted.jpg</a></td></tr><tr><td><h4><i class="fa-terminal" style="color:$primary;">:terminal:</i></h4></td><td><strong>IELTS Preparation</strong></td><td>Get ready for IELTS with<br>focused practice materials.</td><td><a href="https://app.gitbook.com/o/nzDwy2xPI0Jvaf87bK7r/s/u6U610xdWHml35Ewr5cN/">Vocabulary</a></td><td><a href=".gitbook/assets/api-reference.jpg">api-reference.jpg</a></td></tr></tbody></table>

&#x20;

***



{% columns %}
{% column width="50%" %}
## Get started in minutes

Make your first API call in under 5 minutes.

This quickstart walks through the basic setup: create an account, generate an API key, and send a test request. The examples use the same request in several languages, so you can start with the one that matches your stack.

{% hint style="info" icon="sparkle" %}
**Customize your first request**

Explain what you're building and let AI tweak your quickstart.

<button type="button" class="button primary" data-action="ask" data-icon="gitbook-assistant">What are you building?</button>
{% endhint %}

{% hint style="warning" icon="life-ring" %}
**Need some help?**

Troubleshoot common issues or ask for help.

<details>

<summary>I get a 401 Unauthorized error</summary>

Check that your API key is present and valid.

Make sure you replaced `YOUR_API_KEY` in the example.

Confirm the `Authorization` header uses `Bearer YOUR_API_KEY`.

</details>

<details>

<summary>I get a 400 Bad Request error</summary>

Check your request body first.

Make sure the JSON is valid and the `message` field is included.

Also confirm you send `Content-Type: application/json`.

</details>

<details>

<summary>The request succeeds, but the result is not what I expect</summary>

Start with the sample payload before testing custom input.

Check the response `status` field to confirm whether the request was only queued.

If you change the payload shape, verify the endpoint accepts those fields.

</details>

<details>

<summary>My local example does not run</summary>

Check that your runtime and dependencies are installed.

For JavaScript, install the SDK before running the example.

For Python, make sure `requests` is available in your environment.

</details>

<button type="button" class="button primary" data-action="ask" data-icon="gitbook-assistant">Explain what's happening...</button>
{% endhint %}

With your first request done, use the guides for deeper setup and the API reference for endpoints and parameters.

<a href="https://app.gitbook.com/s/vmRG1n0NCvZQL0rZHN2t/getting-started/getting-started" class="button primary" data-icon="rocket-launch">Get started</a> <a href="https://app.gitbook.com/o/nzDwy2xPI0Jvaf87bK7r/s/u6U610xdWHml35Ewr5cN/" class="button secondary" data-icon="terminal">API reference</a>

&#x20;

&#x20;
{% endcolumn %}

{% column width="50%" %}
{% stepper %}
{% step %}
#### Create your API key

Set up your account, then generate an API key for local testing and your first integration.

<a href="http://app.gitbook.com/join" class="button primary">Sign up</a><a href="http://app.gitbook.com/join" class="button secondary">Log in</a>
{% endstep %}

{% step %}
#### Make your first request

Pick a language below, replace `YOUR_API_KEY`, and run.

{% tabs %}
{% tab title="JavaScript" %}
{% code overflow="wrap" %}
```javascript
// Import the SDK
import ExampleAPI from "example-api";

// Initialize the client
const client = new ExampleAPI({ apiKey: "YOUR_API_KEY" });

// Send your first message
const response = await client.messages.send({
  message: "Hello, world!"
});
```
{% endcode %}
{% endtab %}

{% tab title="Python" %}
{% code overflow="wrap" %}
```python
import requests

response = requests.post(
    "https://api.example.com/messages",
    headers={
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json",
    },
    json={
        "message": "Hello, world!"
    },
)

print(response.json())
```
{% endcode %}
{% endtab %}

{% tab title="cURL" %}
{% code overflow="wrap" %}
```bash
curl -X POST https://api.example.com/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello, world!"
  }'
```
{% endcode %}
{% endtab %}

{% tab title="Go" %}
{% code overflow="wrap" expandable="true" %}
```go
package main

import (
    "bytes"
    "fmt"
    "io"
    "net/http"
)

func main() {
    body := []byte(`{"message":"Hello, world!"}`)

    req, err := http.NewRequest("POST", "https://api.example.com/messages", bytes.NewBuffer(body))
    if err != nil {
        panic(err)
    }

    req.Header.Set("Authorization", "Bearer YOUR_API_KEY")
    req.Header.Set("Content-Type", "application/json")

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    responseBody, err := io.ReadAll(resp.Body)
    if err != nil {
        panic(err)
    }

    fmt.Println(string(responseBody))
}
```
{% endcode %}
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
#### Parse the response

If the request succeeds, you should get a response like this:

{% code title="response.json" overflow="wrap" %}
```json
{
  "id": "msg_1234567890",
  "message": "Hello, world!",
  "status": "queued",
  "createdAt": "2026-01-01T12:00:00Z"
}
```
{% endcode %}
{% endstep %}
{% endstepper %}
{% endcolumn %}
{% endcolumns %}
