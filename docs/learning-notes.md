# Learning Notes

## Glossary

| Term | Meaning |
| --- | --- |
| Offensive security | Authorised assessment that identifies weaknesses so they can be addressed. |
| Defensive security | Measures that prevent, detect and respond to security threats. |
| Authentication | Verification of a user or service identity. |
| Authorisation | A decision about whether an identity may perform an action on a resource. |
| Broken access control | A weakness that lets an identity act outside its intended permissions. |
| Data integrity | The accuracy and consistency of records and their protection against unauthorised changes. |
| Least privilege | Granting the minimum permissions required for a task. |

## HTTP status codes

| Status | Meaning | What it establishes |
| --- | --- | --- |
| 200 OK | The server reports that it successfully handled the request. | The request succeeded at the HTTP level. Assessing whether access was appropriate requires separate evidence. |
| 301 Moved Permanently | The server indicates that a resource has a permanent new URI, usually supplied in the Location header. | The response directs the client to another location. A redirect alone provides no evidence that permissions were checked. |
