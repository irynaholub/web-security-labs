# Android lab: OWASP UnCrackable Apps

University lab, Igor Sikorsky Kyiv Polytechnic Institute, 2025.

The [UnCrackable Apps](https://mas.owasp.org/crackmes/) are training apps from OWASP. Each one hides a secret string and tries to stop you from analysing it. I ran them in an Android emulator.

**Tools:** Bytecode Viewer, CyberChef, Frida

**Spoiler:** this page contains the solutions for Levels 1 and 2.

## Level 1

### Finding the secret

I opened the app in Bytecode Viewer and followed the "Verify" button to the method that checks the input. The code contained both parts needed to recover the secret:

- the encrypted secret, stored as Base64
- the AES key, stored as a hex string

The app used AES in ECB mode. I decrypted the value in CyberChef and got `I want to believe`.

### Bypassing the root checks

On a rooted device, the app shows "Root detected!" and closes. The class `sg.vantagepoint.a.c` has three checks:

| Method | What it looks for |
|---|---|
| `a()` | the `su` program in the `PATH` folders |
| `b()` | `test-keys` in the Android build tags |
| `c()` | common root files, such as `/system/app/Superuser.apk` |

I used Frida to replace all three methods so that they always return `false`:

```javascript
Java.perform(function() {
    var c = Java.use("sg.vantagepoint.a.c");
    c.a.implementation = function() { return false; };
    c.b.implementation = function() { return false; };
    c.c.implementation = function() { return false; };
});
```

```
frida -U -f owasp.mstg.uncrackable1 -l bypass_root.js
```

## Level 2

This time the Java code loads a native library with `System.loadLibrary("foo")`, and the check happens there. I opened `libfoo.so` in a hex view and found the secret as plain text: `Thanks for all the fish`.

The root checks were the same, but in a different class (`sg.vantagepoint.a.b`), so I only had to change the class name in my script.

## How to fix it

- **Do not store secrets or keys in the app.** Anyone can download the app and read its code. Check secrets on the server.
- **Moving a secret to native code does not hide it.** It was still readable as plain text.
- **Do not rely on root detection alone.** It runs on the user's device, so the user can change its result. It can slow an attacker down, but it cannot protect a secret.
