# OWASP Juice Shop challenges Report

For the activity, three Broken Authentication OWASP Juice Shop challenges were chosen:
* Password Strength
* Reset Jim's password
* Change Bender's password 

## Password Strength

<ins>**Task:**</ins> Log in with the administrator's user credentials without previously changing them or applying SQL Injection.

To tackle this challenge, firstly there is the need to discover admin's email, since there is the possibility in the site to leave feedbacks and product recensions.

In the "About Us" page, the first feedback is from _***in@juice-sh.op_: it could be that the three obfuscated characters are "adm", creating admin@juice-sh.op; nevertheless this observation is not conclusive, so the product recensions are controlled.

In the product recensions, the email of whoever commented is fully visible, and by checking all the recensions, the admin email appear two times already in the first product page:

![Product recension 1](imgs/insecureComment1.png)

![Product recension 2](imgs/insecureComment2.png)

Confirming the supposition that the admin email is **admin@juice-sh.op**

Since is given by the challenge the information that the admin password is extremely weak, a brute-force attack can be tryed using the login page, using the most weak / common passwords that an admin could use.

The passwords used for the brute-force attack were chosen by looking at the [List of the most passwords](https://en.wikipedia.org/wiki/List_of_the_most_common_passwords)

The attempt to access was performed by using the most common ones in decrescent order, the eleventh password, `admin123`, was the right one, managing to gain access to the admin account.

![Password Strength completed](imgs/success1.png)

## Reset Jim's password

<ins>**Task:**</ins> Reset Jim's password via the Forgot Password mechanism with the original answer to his security question.

It is reasonable to assume that Jim email would be jim@juice-sh.op, but to ascertain it, the product recensions could be useful once again.

* Green Smoothie

* 
![Jim recension 1](imgs/jim1.png)

* OWASP Juice Shop Holographic Sticker

![Jim recension 2](imgs/jim2.png)

* OWASP Juice Shop-CTF Velcro Patch

![Jim recension 3](imgs/jim3.png)

What is courious is that two of three of his comments are Star-Trek oriented, he cites: the [replicator](https://en.wikipedia.org/wiki/Replicator_(Star_Trek)) and the [starfleet](https://it.wikipedia.org/wiki/Flotta_Stellare), while the meaning of the second comment remains unknown.

To discover if there exist any connection between a person named Jim and Star Trek, a rapid browser search returned an interesting result: Jim is the nickname of the most famous fictional character of Star Trek, James T. Kirk

So, the Jim user in OWASP Juice Shop represent James Kirk.

Since nothing about the password can be deducted, there is the possibility to use the option "Forgot Password" to see if there is the possibility to exploit the information available online to exploit the "Security Question" that is mandatory the accounts, leveraging the fame of the character.

Jim's security question is the middle name of its eldest sibling.

![Jim security question](imgs/securityQuestion.png)

Jim actually has a brother named George Samuel Kirk, so by using `Samuel` as answer for the security question there is the possibility to change te password, the choice for the new password was `star-wars`.

![Change of password](imgs/changeOfPassword.png)

To verify the change of password, an attempt was made using `star-wars` as password, the attempt was succesful.

![Succesful login in Jim's account](imgs/inJimAccount.png)

## Change Bender's password 

<ins>**Task:**</ins> Change Bender's password into _slurmCl4ssic_ without using SQL Injection or Forgot Password.

The task of the challenge doesn't allow to use the previous method to change Bender's password, so an alternative method has to be found.

There is the possibility for the users to change the password

![Display of feature](imgs/changePasswordMenu.png)

By clicking on it, the page for the change of password appears.

![Display of feature](imgs/changePasswordSection.png)

Using Jim's account, since the access was made possible in the previous challenge, this feature was used.

By looking at its respective HTTP request, `/rest/user/change-password?current=star-wars&new=star-wars1&repeat=star-wars1`, it can be observed that both the current and new passwords are transmitted as query string parameters within a GET request.
Also, the request reveals that the user is identified solely by the `Authorization: Bearer <token>` header, and the current password in not validated.

![HTTP request for changing the password](imgs/httpJimRequest.png)

To proceed with the account, Bender's token must be obtained.

To gain it, using SQL Injection, the access in Bender's account was made.

![SQL Injection](imgs/benderAccess1.png)

Then, by inspecting an HTTP request after the access, Bender's token can be retrieved

![HTTP REQ with Bender's token](imgs/tokenBender.png)

The final part was to craft the HTTP request, since the current password was never used, it was removed form the crafted query, since the real password in unknown, the new password _slurmCl4ssic_ was inserted in the field for the new password, and Bender's token was used for the `Authorization: Bearer`.

`curl.exe -X GET "http://127.0.0.1:3000/rest/user/change-password?new=slurmCl4ssic&repeat=slurmCl4ssic" -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJkYXRhIjp7ImlkIjozLCJ1c2VybmFtZSI6IiIsImVtYWlsIjoiYmVuZGVyQGp1aWNlLXNoLm9wIiwicGFzc3dvcmQiOiIwYzM2ZTUxN2UzZmE5NWFhYmYxYmJmZmM2NzQ0YTRlZiIsInJvbGUiOiJjdXN0b21lciIsImRlbHV4ZVRva2VuIjoiIiwibGFzdExvZ2luSXAiOiIiLCJwcm9maWxlSW1hZ2UiOiJhc3NldHMvcHVibGljL2ltYWdlcy91cGxvYWRzL2RlZmF1bHQuc3ZnIiwidG90cFNlY3JldCI6IiIsImlzQWN0aXZlIjp0cnVlLCJjcmVhdGVkQXQiOiIyMDI2LTEyLTMxIDE2OjI4OjQyLjg1MiArMDA6MDAiLCJ1cGRhdGVkQXQiOiIyMDI2LTEyLTMxIDE2OjI4OjQyLjg1MiArMDA6MDAiLCJkZWxldGVkQXQiOm51bGx9LCJiaWQiOjMsImlhdCI6MTc5ODc0OTIzMX0.no0JhxfTkqG5SFXr-PFrY7HuAj2MiOiaPw0mS7iCEWPkO8niQdrodZ_2BdJC29uPDqhBrxnQbb1zTxRGbICQL7WRopDYT3OURDzCJWFh9unrRbo4LjwMdk7PWDEpOHStGtj60m1RtE4emmAQvzB9GuG_gutLvSXm-A3PUmFaVfo"`

![Shell command](imgs/commandBender.png)

Returning on OWASP Juice Shop, the success banner for this challenge was displayed.

![Banner of the challenge](imgs/successBanner.png)

To verify the successful exploitation of this vulnerability, authentication was attempted using the newly set password, resulting in a successful login.

![Access with new password](imgs/benderAccess2.png)

## Results

All three challenges were completed.

The difficulty of the challenges progressively increased: the first was a classic Weak Password Policy vulnerability, while the second and third involved more complex Broken Access Control and Improper Input Validation flaws.

The second challenge introduced the interesting mechanic of gathering information online about the target in order to exploit the Insecure Security Question mechanism.

The third challenge, instead, required a different attack vector: it led to HTTP traffic analysis and the manual crafting of an HTTP request, even though obtaining the necessary authentication token still required SQL Injection on the login endpoint.

Together, these tasks demonstrated multiple exploitation paths within the broader category of Broken Authentication vulnerabilities.​

