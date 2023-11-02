# Why should you do unit tests?
## Finding bugs earlier
Earlier a bug is discovered the less time (money) will be spent. If a bug is found during development, it is a lot less damage then in production
## Repeatable
Can be ran over and over, prevent from breaking the application
## Code quality
Testable code is quality code - characteristics match and overlap

If a test is getting too complicated (it makes a lot more stuff and its not compact, struggling with naming), the code that is being tested is probably low quality.
# What to test?
## Domain logic
The logic that is specific to your application
## Infrastructure code
The code that connects to a database, takes an incoming request, etc.
