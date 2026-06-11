# Scope
- Target IP: `10.114.179.9`
- Access: `http://10.114.179.9`
- Goal: Find the flag on your neighbour's logged in page!
***
# Process
When accessing the target via http in a browser, we get to a login page (`http://10.114.179.9/login.php`). A username and password is required, but there's a hint about guest accounts. When we view the source code of the website we can notice a developer note: 
```html
<!-- use guest:guest credentials until registration is fixed. "admin" user account is off limits!!!!! -->
```
We log in using the `guest` username and `guest` password. Doing so lands us on a guest profile. We can observe the URL changing to: `http://10.114.179.9/profile.php?user=guest`. Notice the `user=guest`, once changed to `user=admin`, making the full URL: `http://10.114.179.9/profile.php?user=admin`. The flag is revealed.
***
# Conclusion
- Vulnerability: Insecure Direct Object Reference (IDOR)
- Flag: `flag{66be95c478473d91a5358f2440c7af1f}`