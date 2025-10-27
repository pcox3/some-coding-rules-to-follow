# Some Coding Rules To Follow

This repo contains coding rules to follow as you build efficient and resilient systems. Building resilient systems isn't just about what the system can do, but also what the system can endure. Follow these rules to catch excetions in production before they occur. </br></br>

1. Avoid too many condition statements within a block of code. Example, too many if statements within a function; there lies a potential bug.
2. A try-catch should protect the system from chaos, not conceal your carelessness.Example using a try-catch to prevent a null pointer exception than actually finding where the data is being set to null.
3. 
