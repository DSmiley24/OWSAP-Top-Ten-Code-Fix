# OWSAP-Top-Ten-Code-Fix

1. the route at the top of the code is no good, because whoever is logging in can just paste a different url and get access to ANYONE's data. So I changed it to ensure authentication.

2. This has the same issue as number 1. It's basically the same thing, ensuring that whoever is requesting access IS ALSO whoever is allowed access.

3. MD5 is great for people who brute force things! It's vulnerable again brute forcing, is what I'm trying to say. Bcrypt is better

4. I literally did the exact same thing as number 3, but for this problem.

5. The code snippet was at a very big risk of code injection, so I re-wrote it to treat the user input strictly as data and not as executable code. Therefore no more injection threat.

6. Wow would you look at that, code injection! I forced the input to be a string so anything like that gets blocked. Nerds.

7. Literally all you need to break this bit of code is an email. No password or nothing.

8. Basically if the src website gets hacked then your own site is pretty much cooked. So, I ensured that even IF the other site gets hacked MY site cannot be affected because I check the other sites integrity.

9. Yeah, we put too much trust in the public. So I ensured that the only url inputs that could be accepted are non-suspicious ones, like "http" and "https"

10. Basically all that's done here is ensuring that passwords can't be read due to hashing.
