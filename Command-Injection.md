## About Command Injection
Command injection is a type of vulnerability where the user's input is directly executed by the server. If this isn't corrected, attackers can execute massively dangerous commands by using characters like ;, &&, and |. In PHP, functions such as passthru() and system() can be severely exploited.

This can be mitigated by not accepting user inputs in passthru() and system() calls, as well as using prepard statements for file-handling APIs.
