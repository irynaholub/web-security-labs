# Web security lab: Google Gruyere

University lab, Igor Sikorsky Kyiv Polytechnic Institute, 2025.

[Google Gruyere](https://google-gruyere.appspot.com/) is a deliberately vulnerable web app made for training. I worked through its exercises in my own sandbox instance. These are the four findings I found most useful.

## 1. Any user can become admin

**What I saw:** the "Is admin" option is only hidden in the interface for normal users. The server still accepts the value.

**Proof:** I opened this URL as a normal user, and my account became an admin account:

```
/saveprofile?action=update&is_admin=True
```

**Why it works:** the server never checks who is sending the request.

**Fix:** check on the server that the current user is an admin before changing roles. Hiding a button is not access control.

## 2. Stored XSS in snippets

**What I saw:** the app removes some dangerous HTML from snippets, but not all of it.

**Proof:** this snippet runs JavaScript when someone moves the mouse over the link:

```html
<a onmouseover="alert(1)" href="#">read this!</a>
```

**Why it works:** `sanitize.py` uses a list of forbidden attributes, and `onmouseover` is not on it.

**Fix:** allow only a short list of safe tags and attributes instead of trying to list every bad one.

## 3. Deleting a snippet without the user's intent (CSRF)

**What I saw:** a snippet is deleted with a simple GET request, and there is no token.

**Proof:** I put the delete link behind an image. When a logged-in user clicks it, their snippet is deleted without any confirmation:

```html
<a href="/deletesnippet?index=0"><img src="/cheese.png"></a>
```

**Fix:** use POST for actions that change data, and check a unique CSRF token.

## 4. Reading files outside the upload folder (path traversal)

**What I saw:** the app blocks a direct path, but not an encoded slash.

**Proof:** this request returned the contents of a file I should not be able to read:

```
/..%2fsecret.txt
```

**Fix:** decode the path first, resolve it, and then check that it is still inside the allowed folder.

## What I learned

Three of these four bugs have the same cause: the server trusts what the browser sends. So the first thing I now check is what happens when I send the request directly, without the interface.
