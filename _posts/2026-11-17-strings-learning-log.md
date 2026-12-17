---
layout: post
title: "Strings CTF Learning Log (Mobile Hacking Lab)"
date: 2026-11-17
categories: [android, frida, ctf]
tags: [frida, jadx, mobile-hacking-lab, reverse-engineering]
---


This is my learnong log for the Strings CTF from Mobile Hacking Lab. It's a beginner CTF. Since this is a learning log it's not a normal CTF walkthrough, just a record of how I solved this.


First I opened up jadx for a look at the app
![[Pasted image 20261113112815.png]]

Looks like Activity2 is what we want to target.

Looking at Activity2

![[Pasted image 20261113112912.png]]

I can see it's doing something with encryption. It's also loading the native library flag

![[Pasted image 20261113113037.png]]

But that's a native library and won't decompile in jadx.

![[Pasted image 20261113113105.png]]


```shell
 adb shell am start com.mobilehackinglab.challenge/.Activity2
```


![[Pasted image 20261113112745.png]]

Checked activity2kt and found a fixed iv

![[Pasted image 20261113185558.png]]


Need to get a frida script to hook decrypt()

```javascript
Java.perform(function () {
    var Activity2 = Java.use("com.mobilehackinglab.challenge.Activity2");

    Activity2.decrypt.overload(
        'java.lang.String', 'java.lang.String', 'javax.crypto.spec.SecretKeySpec'
    ).implementation = function (algorithm, cipherText, key) {
        var result = this.decrypt(algorithm, cipherText, key);
        console.log("[decrypt] algo=" + algorithm);
        console.log("[decrypt] cipherText=" + cipherText);
        console.log("[decrypt] result=" + result);
        return result;
    };

    // Also hook getflag in case it's reachable directly
    Activity2.getflag.implementation = function () {
        var flag = this.getflag();
        console.log("[getflag] " + flag);
        return flag;
    };
});
```


now run the script 

```shell
frida -U -f com.mobilehackinglab.challenge -l hook.js --no-pause
```

![[Pasted image 20261113190035.png]]

Damn all it did was crash. Turns out I got the format wrong.

```shell
adb shell am start -a android.intent.action.VIEW -d "mhl://labs/<any_base64_value>" com.mobilehackinglab.challenge/.Activity2
```

```shell
adb shell am start -a android.intent.action.VIEW -d "mhl://labs/dGVzdA==" com.mobilehackinglab.challenge/.Activity2
```



Okay let's try learning frida-trace

```shell
 frida-ps -Ua
```

![[Pasted image 20261113195904.png]]

Run frida trace:
```shell
frida-trace -U -I "Activity2" Strings
```

Trace all functions in a module

```shell
frida-trace -U -I "Activity2!*" Strings
```


okay so
```shell
frida-trace -U -f com.mobilehackinglab.challenge -j "com.mobilehackinglab.challenge.Activity2!*"
```


still a fail

So is this even working?

![[Pasted image 20261117084233.png]]

Something about the class not being loaded. Damn.

So this script should fix it:

```javascript
Java.perform(function () {
    // Force-resolve the class immediately — loads it from the APK even if unused so far
    var Activity2 = Java.use("com.mobilehackinglab.challenge.Activity2");

    // Neutralize the date-pref check
    var SharedPreferencesImpl = Java.use("android.app.SharedPreferencesImpl");
    SharedPreferencesImpl.getString.implementation = function (key, defValue) {
        if (key === "UUU0133") {
            var d = new Date();
            var dateStr = ("0" + d.getDate()).slice(-2) + "/" +
                          ("0" + (d.getMonth() + 1)).slice(-2) + "/" + d.getFullYear();
            console.log("[*] Faking UUU0133 -> " + dateStr);
            return dateStr;
        }
        return this.getString(key, defValue);
    };

    Activity2.decrypt.overloads.forEach(function (o) {
        console.log("[decrypt overload] " + o.toString());
    });

    Activity2.decrypt.overload(
        "java.lang.String", "java.lang.String", "javax.crypto.spec.SecretKeySpec"
    ).implementation = function (algorithm, cipherText, key) {
        var result = this.decrypt(algorithm, cipherText, key);
        console.log("[decrypt] result=" + result);
        return result;
    };

    Activity2.getflag.implementation = function () {
        var flag = this.getflag();
        console.log("[getflag] " + flag);
        return flag;
    };

    console.log("[*] Hooks installed, class resolved.");
});
```



okay so now run

```shell
frida -U -f com.mobilehackinglab.challenge -l hook.js
```


yahoo it worked
![[Pasted image 20261117084355.png]]

Then run the intent again with a random base64 value
```shell
adb shell am start -a android.intent.action.VIEW -d "mhl://labs/dGVzdA==" com.mobilehackinglab.challenge/.Activity2
```

Aw yeah I got the flag:

![[Pasted image 20261117084631.png]]



