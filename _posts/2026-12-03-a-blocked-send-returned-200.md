---
title: A blocked send returned 200, so Turbo showed nothing
date: 2026-12-03
summary: 'A spam send was blocked and the user never saw why. The controller re-rendered the form with status 200, and Turbo only swaps a page for a form response that is not 2xx.'
topics: [Ruby and Rails, JavaScript]
---

A support report asked why one invoice email did not go out. The log answered it in a minute: the app had blocked the send, on purpose. What it did not do was tell the person at the keyboard.

The account was ten minutes old. Between 7:20 and 7:22 PM it sent ten emails with the subject "salam" and the message "bro", one recipient each. At 7:27 it tried a Danish MobilePay phishing message with links in the body. My send limit has a link rule for unpaid accounts, so it stopped that send and mailed me an alert. The customer saw nothing and tried again. There were 77 POSTs to the same invoice's compose action.

The controller rendered the form again on a stopped send:

```ruby
render action: "new"
```

No status, so Rails answered 200. Turbo only replaces the page for a form submission that comes back with a status other than 2xx. A 200 with a new body means "nothing happened", so the browser kept the old page, and the error message and flash never appeared. On the server the block was logged, the invoice got no sent date, and the user was still looking at the same form.

The fix was one argument:

```ruby
render action: "new", status: :unprocessable_entity
```

That made the error show. It also exposed a second bug: after Turbo re-rendered the form, the recipient picker was a plain list box. The picker was started on `turbo:load` only:

```js
$(document).on('turbo:load', function() {
```

A form re-render fires `turbo:render`, not `turbo:load`. The setup code already removes the old picker and its click handlers before it builds a new one, so it was safe to run twice:

```js
$(document).on('turbo:load turbo:render', function() {
```

One request spec had asserted 200 for the blocked send, which is how the bug survived. It now expects `:unprocessable_entity`. The page loads in the same file still return 200, because those are GETs.

A validation stop is not a page view. If Turbo is going to show the error, the server has to say the request failed.
