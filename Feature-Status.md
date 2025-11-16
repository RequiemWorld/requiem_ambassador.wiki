We're using some variation of clean architecture/the ports and adapters pattern. All of the important functionality for most features exists independently of frameworks, especially the request making/filtering code as a unit. The code to make a request and filter the response exists and is tested independently, all code that will make a request to get a response for the downstream client will use it. The only thing to develop once a feature like this is done, is networking/adapter code to take requests in, pass them through, and translate out the result.

- This is not an absolute testing approach and "discipline" does mean that hypothetically the code for making a request could use something other than the bullet proof code that we have developed.
  - This is not likely due to myself being the only one developing this, and understanding what this is supposed to do, thoroughly. 
  - This is not enough in the presence of better techniques, which this did not start with the skill for. Each feature will eventually have an end to end acceptance test verifying that the final application with everything wired up together works correctly.
- In the absence of acceptance tests, and with the discipline currently applied, you can trust that these features are effectively implemented by the application layer classes that form them, and the BDD style unit tests that prove that they work.


## Security Features
- [+] [Request/Response filtering (HTTP Evasion Protection)](https://github.com/RequiemWorld/requiem_ambassador/blob/main/requiem_ambassador/http_proxy/security.py#L48C1-L48C69)
  - [+] [Transfer-Encoding removal (case sensitive)](https://github.com/RequiemWorld/requiem_ambassador/blob/main/tests/http_proxy/secure_requesting/test_encoding_header_sanitization.py#L49)
  - [+] [Transfer-Encoding removal (case insensitive)](https://github.com/RequiemWorld/requiem_ambassador/blob/main/tests/http_proxy/secure_requesting/test_encoding_header_sanitization.py#L59)
  - [+] [Transfer-Encoding removal (multiple headers/casings at once)](https://github.com/RequiemWorld/requiem_ambassador/blob/main/tests/http_proxy/secure_requesting/test_encoding_header_sanitization.py#L68)